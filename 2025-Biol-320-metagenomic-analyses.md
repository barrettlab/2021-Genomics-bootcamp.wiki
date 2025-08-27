#### PART I: Class skips this: Data processing with kraken2 and bracken in Linux
```bash
#    conda create -p /usr/local/src/conda_envs/microbiome_env -y
#    conda activate /usr/local/src/conda_envs/microbiome_env
#    conda install -c bioconda kraken2 bracken -y
#    
#    
#    # Create the output directory
#    mkdir -p fastp
#    
#    # Loop through paired-end files
#    for file in reads/*_R1.fastq.gz; do
#        base=$(basename $file _R1.fastq.gz)
#        R1="reads/${base}_R1.fastq.gz"
#        R2="reads/${base}_R2.fastq.gz"
#        output_R1="fastp/${base}_R1.fastq.gz"
#        output_R2="fastp/${base}_R2.fastq.gz"
#    
#        fastp -i $R1 -I $R2 -o $output_R1 -O $output_R2 -w 24 -l 35 --trim_poly_x --trim_poly_g --cut_right
#    done
#    
#    conda activate /usr/local/src/conda_envs/microbiome_env
#    
#    # Build databases
#    kraken2-build --download-library bacteria --db kraken_db2
#    kraken2-build --download-library fungi --db kraken_db2
#    kraken2-build --download-library viral --db kraken_db2
#    kraken2-build --download-library plant --db kraken_db2
#    
#    kraken2-build --download-taxonomy --threads 48 --db kraken_db2
#    kraken2-build --build --threads 40 --db kraken_db2
#    
#    # Migrate files from myco to new server
#    
#    rsync -avzP --info=progress2 --no-compress=*.fastq.gz -e "ssh -T -c aes128-ctr -o Compression=no -x" \
#    /data/cbarrett/2022_biol320/fastp \
#    cfb0001@LSB5211.wvu-ad.wvu.edu:/Data/cbarrett/2025_Lonicera/fastp/



#    # Run kraken
#    mkdir -p kraken_output_test
#    
#    for file in fastp/*_R1.fastq.gz; do
#        base=$(basename "$file" _R1.fastq.gz)
#        R1="fastp/${base}_R1.fastq.gz"
#        R2="fastp/${base}_R2.fastq.gz"
#        kraken_report="kraken_output_test/${base}_report.txt"
#        kraken_output="kraken_output_test/${base}_output.txt"
#    
#        kraken2 --db kraken_db --threads 80 --paired \
#            --report "$kraken_report" \
#            --output "$kraken_output" \
#            "$R1" "$R2"
#    done
#    
#    # Build bracken DB
#    bracken-build -k 35 -l 150 -t 80 -d kraken_db
#    
#    
#    # run bracken
#    mkdir -p bracken_output
#    
#    for report in kraken_output_test/*_report.txt; do
#        base=$(basename $report _report.txt)
#        bracken_output="bracken_output/${base}_bracken.txt"
#    
#        bracken -d kraken_db -i $report -o $bracken_output -r 150 -l S
#    done
#    
#    
#    # conda install bioconda::krakentools # This breaks, didn't work!
#    
#    # Download and install
#    
#    cd /usr/local/src
#    sudo wget https://github.com/jenniferlu717/KrakenTools/archive/master.zip
#    sudo unzip master.zip
#    sudo cp *.py /usr/local/bin
#    
#    cd /Data/cbarrett/2025_Lonicera/bracken_output
#    
#    # Combine with KrakenTools
#    
#    combine_bracken_outputs.py --files *bracken.txt -o combined.txt
```



####################

#### PART II. Class does these steps to analyze data in R

```bash
# Bracken Abundance Analysis Tutorial Script

# ---- Pre-Tutorial (Full Pipeline from Raw Data) ----

# Install all packages (run only once)
install.packages(c(
  "tidyverse",     # Includes ggplot2, dplyr, tidyr, readr, etc.
  "vegan",         # For NMDS and PERMANOVA
  "ggrepel",       # For label repelling in ggplot2
  "tibble",        # Enhanced data frames
  "janitor",       # Data cleaning utilities
  "FSA",           # For Dunn's test
  "ggpubr",        # ggplot2-based publication-ready plots & stat tests
  "pheatmap",      # Pretty heatmaps
  "RColorBrewer"   # Color palettes for heatmaps
))

# Load libraries
library(tidyverse)
library(vegan)
library(ggrepel)
library(tibble)
library(janitor)

# Read combined Bracken output and metadata
bracken_raw <- read.delim("combined.txt", header = TRUE)
metadata <- read.delim("pops.tsv", header = FALSE)
colnames(metadata) <- c("Sample", "Population")
metadata$Sample <- gsub("_trimmed", "", metadata$Sample)
metadata$Sample <- gsub("-", "_", metadata$Sample)

# Extract only abundance fraction columns
abund_cols <- grep("_frac$", colnames(bracken_raw), value = TRUE)
abundance <- bracken_raw[, c("name", abund_cols)]
colnames(abundance) <- gsub("_bracken.txt_frac", "", colnames(abundance))

# Convert to long format
tidy_abundance <- abundance %>%
  pivot_longer(-name, names_to = "Sample", values_to = "Abundance")

# Make sample names match
tidy_abundance$Sample <- gsub("\\.", "_", tidy_abundance$Sample)

# Merge with metadata
tidy_abundance <- left_join(tidy_abundance, metadata, by = "Sample")

# If duplicate population columns exist (e.g., Population.x and Population.y), fix using base R
if ("Population.y" %in% colnames(tidy_abundance)) {
  tidy_abundance$Population <- tidy_abundance[["Population.y"]]
  tidy_abundance <- tidy_abundance[, !(colnames(tidy_abundance) %in% c("Population.x", "Population.y"))]
}

# Remove rare taxa: total abundance < 0.01 or present in <3 samples
taxon_summary <- tidy_abundance %>%
  group_by(name) %>%
  summarize(total_abundance = sum(Abundance),
            present_in_samples = sum(Abundance > 0))

taxa_to_keep <- taxon_summary %>%
  filter(total_abundance >= 0.01, present_in_samples >= 3) %>%
  pull(name)

abundance_filtered <- tidy_abundance %>%
  filter(name %in% taxa_to_keep)

# Remove sample outliers: total abundance < 0.05 or <10 taxa
sample_summary <- abundance_filtered %>%
  group_by(Sample) %>%
  summarize(total_abundance = sum(Abundance),
            nonzero_taxa = sum(Abundance > 0))

outlier_samples <- sample_summary %>%
  filter(total_abundance < 0.05 | nonzero_taxa < 10) %>%
  pull(Sample)

abundance_clean <- abundance_filtered %>%
  filter(!Sample %in% outlier_samples)

# Filter metadata here too!
metadata_clean <- metadata %>%
  filter(Sample %in% unique(abundance_clean$Sample))
  
# Create ordination matrix
ord_matrix_clean <- abundance_clean %>%
  select(Sample, name, Abundance) %>%
  pivot_wider(names_from = name, values_from = Abundance, values_fill = 0) %>%
  column_to_rownames("Sample")

#### Skip this part!
#### # Save cleaned data
#### write.csv(abundance_clean, "abundance_clean.csv", row.names = FALSE)
#### write.csv(ord_matrix_clean, "ordination_matrix_clean.csv")
#### 
#### # ---- Begin Tutorial ----
#### 
#### # 1. Read in cleaned data
#### abundance_clean <- read.csv("abundance_clean.csv")
#### ord_matrix_clean <- read.csv("ordination_matrix_clean.csv", row.names = 1)
#### metadata <- read.delim("pops.tsv", header = FALSE)
#### colnames(metadata) <- c("Sample", "Population")
#### metadata$Sample <- gsub("_trimmed", "", metadata$Sample)
#### metadata$Sample <- gsub("-", "_", metadata$Sample)
#### End skipped part

# 2. NMDS with all populations
nmds <- metaMDS(ord_matrix_clean, distance = "bray", k = 2, trymax = 100)
nmds_df <- as.data.frame(nmds$points) %>%
  rownames_to_column("Sample") %>%
  left_join(metadata, by = "Sample")

ggplot(nmds_df, aes(x = MDS1, y = MDS2, color = Population)) +
  geom_point(size = 3) +
  ggrepel::geom_text_repel(aes(label = Sample), size = 2) +
  theme_minimal() +
  labs(title = "NMDS of All Samples")

# 3. PERMANOVA and post-hoc comparisons
adonis_res <- adonis2(ord_matrix_clean ~ Population, data = metadata_clean, method = "bray", permutations = 999)
print(adonis_res)

# 4. List all unique population names
unique_pops <- unique(metadata_clean$Population)
print(unique_pops)

### this is where you choose your populations/localities ####
# 5. Subset specific populations for student group (example: MS-Okt, NC-Durham, PA-Lawrence)
chosen_pops <- c("MS-Okt", "NC-Durham", "PA-Lawrence")
metadata_subset <- metadata_clean %>% filter(Population %in% chosen_pops)
ord_subset <- ord_matrix_clean[metadata_subset$Sample, ]
abundance_subset <- abundance_clean %>% filter(Sample %in% metadata_subset$Sample)

# 6. Plot subset on full NMDS, color selected, gray all others
nmds_df$group <- ifelse(nmds_df$Population %in% chosen_pops, nmds_df$Population, "Other")

ggplot(nmds_df, aes(x = MDS1, y = MDS2, color = group)) +
  geom_point(size = 3, alpha = 0.8) +
  scale_color_manual(values = c("Other" = "gray", "MS-Okt" = "red", "NC-Durham" = "blue", "PA-Lawrence" = "green")) +
  theme_minimal() +
  labs(title = "Highlight Selected Populations on NMDS")

# 7. Barplots of taxa abundance for selected populations
top_taxa <- abundance_subset %>%
  group_by(name) %>%
  summarize(total = sum(Abundance)) %>%
  slice_max(order_by = total, n = 10) %>%
  pull(name)

plot_data <- abundance_subset %>% filter(name %in% top_taxa)

ggplot(plot_data, aes(x = Sample, y = Abundance, fill = name)) +
  geom_bar(stat = "identity") +
  facet_wrap(~ Population, scales = "free_x") +
  theme_minimal() +
  labs(title = "Top Taxa in Selected Populations") +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))

# 8. PERMANOVA for selected populations
adonis_sub <- adonis2(ord_subset ~ Population, data = metadata_subset, method = "bray", permutations = 999)
print(adonis_sub)

# 9. Diversity measures (Shannon, richness)
library(FSA)       # for Dunn's test
library(ggpubr)    # for easy stat annotations

diversity_df <- abundance_subset %>%
  group_by(Sample) %>%
  summarize(shannon = diversity(Abundance, index = "shannon"),
            richness = sum(Abundance > 0)) %>%
  left_join(metadata_subset, by = "Sample")

# 10. Plot: Shannon diversity
ggplot(diversity_df, aes(x = Population, y = shannon, fill = Population)) +
  geom_boxplot() +
  theme_minimal() +
  labs(title = "Shannon Diversity by Population") +
  stat_compare_means(method = "kruskal.test", label.y = max(diversity_df$shannon) + 0.1)

# 11. Kruskal-Wallis test
kruskal_shannon <- kruskal.test(shannon ~ Population, data = diversity_df)
print(kruskal_shannon)

# 12. Pairwise post-hoc: Dunn's test
dunn_shannon <- dunnTest(shannon ~ Population, data = diversity_df, method = "bonferroni")
print(dunn_shannon)

# 13. Richness: same tests
kruskal_rich <- kruskal.test(richness ~ Population, data = diversity_df)
dunn_rich <- dunnTest(richness ~ Population, data = diversity_df, method = "bonferroni")

print(kruskal_rich)
print(dunn_rich)

# 14. Optional richness boxplot
ggplot(diversity_df, aes(x = Population, y = richness, fill = Population)) +
  geom_boxplot() +
  theme_minimal() +
  labs(title = "Taxon Richness by Population") +
  stat_compare_means(method = "kruskal.test", label.y = max(diversity_df$richness) + 1)


# Identify potential pathogens by keyword search
# Reference sources:
# - Agrios, G.N. (2005). Plant Pathology (5th ed.)
# - USDA ARS Fungal Database
# - NCBI Taxonomy + manual curation

# Define genus lists for each pathogen type

# 15. # Fungal genera
fungal_pathogens <- tibble::tibble(
  name = c(
    "Magnaporthe", "Botrytis", "Puccinia", "Fusarium", "Blumeria",
    "Mycosphaerella", "Colletotrichum", "Ustilago", "Melampsora", "Phakopsora",
    "Rhizoctonia", "Armillaria", "Cercospora", "Cladosporium", "Phytophthora",
    "Pythium", "Stemphylium", "Verticillium", "Ophiostoma", "Cryphonectria",
    "Zymoseptoria", "Diaporthe", "Bipolaris", "Exserohilum", "Stagonospora"
  ),
  Type = "Fungi"
)

# Bacterial genera
bacterial_pathogens <- tibble::tibble(
  name = c(
    "Agrobacterium", "Burkholderia", "Dickeya", "Erwinia", "Pantoea",
    "Pectobacterium", "Pseudomonas", "Ralstonia", "Xanthomonas", "Xylella",
    "Clavibacter", "Curtobacterium", "Rhodococcus", "Streptomyces",
    "Spiroplasma", "Phytoplasma"
  ),
  Type = "Bacteria"
)

# Viral genera
viral_pathogens <- tibble::tibble(
  name = c(
    "Begomovirus", "Bromovirus", "Caulimovirus", "Comovirus", "Cucumovirus",
    "Luteovirus", "Nepovirus", "Orthotospovirus", "Potexvirus", "Potyvirus",
    "Tobamovirus", "Tymovirus"
  ),
  Type = "Virus"
)

# Merge genus classification (fungi, bacteria, virus)
pathogen_classification <- bind_rows(
  fungal_pathogens,
  bacterial_pathogens,
  viral_pathogens
)

# Identify potential pathogens from cleaned abundance data
# Match Genus from each taxon name
pathogen_abundance_all <- abundance_clean %>%
  mutate(Genus = word(name, 1)) %>%
  inner_join(pathogen_classification, by = c("Genus" = "name")) %>%
  group_by(Sample, Population, Genus, Type) %>%
  summarize(total_abundance = sum(Abundance), .groups = "drop")

# ---- Summary Plot: Proportion of pathogen types ----
pathogen_type_summary <- pathogen_abundance_all %>%
  group_by(Type) %>%
  summarize(total = sum(total_abundance)) %>%
  mutate(prop = total / sum(total))

ggplot(pathogen_type_summary, aes(x = Type, y = prop, fill = Type)) +
  geom_col() +
  theme_minimal() +
  labs(title = "Proportion of Pathogens by Type", y = "Proportion", x = "Pathogen Type")

# ---- 1. All pathogen load by sample ----
pathogen_all_by_sample <- pathogen_abundance_all %>%
  group_by(Sample, Population) %>%
  summarize(pathogen_load = sum(total_abundance), .groups = "drop")

ggplot(pathogen_all_by_sample, aes(x = Population, y = pathogen_load, fill = Population)) +
  geom_boxplot() +
  theme_minimal() +
  labs(title = "Total Pathogen Load (All Types) by Population") +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))

kruskal_all <- kruskal.test(pathogen_load ~ Population, data = pathogen_all_by_sample)
print(kruskal_all)
dunn_all <- dunnTest(pathogen_load ~ Population, data = pathogen_all_by_sample, method = "bonferroni")
print(dunn_all)

# ---- 2. Fungal pathogens ----
pathogen_fungi <- pathogen_abundance_all %>% filter(Type == "Fungi")
fungi_by_sample <- pathogen_fungi %>%
  group_by(Sample, Population) %>%
  summarize(pathogen_load = sum(total_abundance), .groups = "drop")

ggplot(fungi_by_sample, aes(x = Population, y = pathogen_load, fill = Population)) +
  geom_boxplot() +
  theme_minimal() +
  labs(title = "Fungal Pathogen Load by Population") +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))

kruskal_fungi <- kruskal.test(pathogen_load ~ Population, data = fungi_by_sample)
print(kruskal_fungi)
dunn_fungi <- dunnTest(pathogen_load ~ Population, data = fungi_by_sample, method = "bonferroni")
print(dunn_fungi)

# ---- 3. Bacterial pathogens ----
pathogen_bacteria <- pathogen_abundance_all %>% filter(Type == "Bacteria")
bacteria_by_sample <- pathogen_bacteria %>%
  group_by(Sample, Population) %>%
  summarize(pathogen_load = sum(total_abundance), .groups = "drop")

ggplot(bacteria_by_sample, aes(x = Population, y = pathogen_load, fill = Population)) +
  geom_boxplot() +
  theme_minimal() +
  labs(title = "Bacterial Pathogen Load by Population") +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))

kruskal_bact <- kruskal.test(pathogen_load ~ Population, data = bacteria_by_sample)
print(kruskal_bact)
dunn_bact <- dunnTest(pathogen_load ~ Population, data = bacteria_by_sample, method = "bonferroni")
print(dunn_bact)

# ---- 4. Viral pathogens ----
pathogen_viruses <- pathogen_abundance_all %>% filter(Type == "Virus")
virus_by_sample <- pathogen_viruses %>%
  group_by(Sample, Population) %>%
  summarize(pathogen_load = sum(total_abundance), .groups = "drop")

ggplot(virus_by_sample, aes(x = Population, y = pathogen_load, fill = Population)) +
  geom_boxplot() +
  theme_minimal() +
  labs(title = "Viral Pathogen Load by Population") +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))

# Skip, because virus data are too few! You'll get an error
#   kruskal_virus <- kruskal.test(pathogen_load ~ Population, data = virus_by_sample)
#   print(kruskal_virus)
#   dunn_virus <- dunnTest(pathogen_load ~ Population, data = virus_by_sample, method = "bonferroni")
#   print(dunn_virus)
#   kruskal_pathogen <- kruskal.test(pathogen_load ~ Population, data = pathogen_by_sample)
#   print(kruskal_pathogen)

library(FSA)
dunn_pathogen <- dunnTest(pathogen_load ~ Population, data = pathogen_by_sample, method = "bonferroni")
print(dunn_pathogen)

########
########

# 16. Now, you can run this for your specific subset of localities:

# Identify potential pathogens by keyword search
# Reference sources:
# - Agrios, G.N. (2005). Plant Pathology (5th ed.)
# - USDA ARS Fungal Database
# - NCBI Taxonomy + manual curation


# ---- Subset: Define selected populations for comparison ----
selected_pops <- c("MS-Okt", "NC-Durham", "PA-Lawrence")

pathogen_subset <- pathogen_abundance_all %>%
  filter(Population %in% selected_pops)

# ---- Summary Plot: Proportion of pathogen types ----
pathogen_type_summary <- pathogen_abundance_all %>%
  group_by(Type) %>%
  summarize(total = sum(total_abundance)) %>%
  mutate(prop = total / sum(total))

ggplot(pathogen_type_summary, aes(x = Type, y = prop, fill = Type)) +
  geom_col() +
  theme_minimal() +
  labs(title = "Proportion of Pathogens by Type", y = "Proportion", x = "Pathogen Type")

# ---- 1. All pathogen load by sample (subset) ----
pathogen_all_by_sample <- pathogen_subset %>%
  group_by(Sample, Population) %>%
  summarize(pathogen_load = sum(total_abundance), .groups = "drop")
pathogen_all_by_sample <- pathogen_abundance_all %>%
  group_by(Sample, Population) %>%
  summarize(pathogen_load = sum(total_abundance), .groups = "drop")

ggplot(pathogen_all_by_sample, aes(x = Population, y = pathogen_load, fill = Population)) +
  geom_boxplot() +
  theme_minimal() +
  labs(title = "Total Pathogen Load (Subset) by Population") +
  scale_fill_manual(values = c("MS-Okt" = "#D55E00", "NC-Durham" = "#0072B2", "PA-Lawrence" = "#009E73")) +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))

kruskal_all <- kruskal.test(pathogen_load ~ Population, data = pathogen_all_by_sample)
print(kruskal_all)
dunn_all <- dunnTest(pathogen_load ~ Population, data = pathogen_all_by_sample, method = "bonferroni")
print(dunn_all)

# ---- 2. Fungal pathogens (subset) ----
pathogen_fungi <- pathogen_subset %>% filter(Type == "Fungi")
pathogen_fungi <- pathogen_abundance_all %>% filter(Type == "Fungi")
fungi_by_sample <- pathogen_fungi %>%
  group_by(Sample, Population) %>%
  summarize(pathogen_load = sum(total_abundance), .groups = "drop")

ggplot(fungi_by_sample, aes(x = Population, y = pathogen_load, fill = Population)) +
  geom_boxplot() +
  theme_minimal() +
  labs(title = "Fungal Pathogen Load (Subset)") +
  scale_fill_manual(values = c("MS-Okt" = "#D55E00", "NC-Durham" = "#0072B2", "PA-Lawrence" = "#009E73")) +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))

kruskal_fungi <- kruskal.test(pathogen_load ~ Population, data = fungi_by_sample)
print(kruskal_fungi)
dunn_fungi <- dunnTest(pathogen_load ~ Population, data = fungi_by_sample, method = "bonferroni")
print(dunn_fungi)

# ---- 3. Bacterial pathogens (subset) ----
pathogen_bacteria <- pathogen_subset %>% filter(Type == "Bacteria")
pathogen_bacteria <- pathogen_abundance_all %>% filter(Type == "Bacteria")
bacteria_by_sample <- pathogen_bacteria %>%
  group_by(Sample, Population) %>%
  summarize(pathogen_load = sum(total_abundance), .groups = "drop")

ggplot(bacteria_by_sample, aes(x = Population, y = pathogen_load, fill = Population)) +
  geom_boxplot() +
  theme_minimal() +
  labs(title = "Bacterial Pathogen Load (Subset)") +
  scale_fill_manual(values = c("MS-Okt" = "#D55E00", "NC-Durham" = "#0072B2", "PA-Lawrence" = "#009E73")) +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))

kruskal_bact <- kruskal.test(pathogen_load ~ Population, data = bacteria_by_sample)
print(kruskal_bact)
dunn_bact <- dunnTest(pathogen_load ~ Population, data = bacteria_by_sample, method = "bonferroni")
print(dunn_bact)

# ---- 4. Viral pathogens (subset) ----
pathogen_viruses <- pathogen_subset %>% filter(Type == "Virus")
pathogen_viruses <- pathogen_abundance_all %>% filter(Type == "Virus")
virus_by_sample <- pathogen_viruses %>%
  group_by(Sample, Population) %>%
  summarize(pathogen_load = sum(total_abundance), .groups = "drop")

ggplot(virus_by_sample, aes(x = Population, y = pathogen_load, fill = Population)) +
  geom_boxplot() +
  theme_minimal() +
  labs(title = "Viral Pathogen Load (Subset)") +
  scale_fill_manual(values = c("MS-Okt" = "#D55E00", "NC-Durham" = "#0072B2", "PA-Lawrence" = "#009E73")) +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))

# Skip viruses
# kruskal_virus <- kruskal.test(pathogen_load ~ Population, data = virus_by_sample)
# print(kruskal_virus)
# dunn_virus <- dunnTest(pathogen_load ~ Population, data = virus_by_sample, method = "bonferroni")
# print(dunn_virus)
# kruskal_pathogen <- kruskal.test(pathogen_load ~ Population, data = pathogen_by_sample)
# print(kruskal_pathogen)

library(FSA)
dunn_pathogen <- dunnTest(pathogen_load ~ Population, data = pathogen_by_sample, method = "bonferroni")
print(dunn_pathogen)


#######

# Plot heatmaps !!!

library(pheatmap)
library(dplyr)
library(tidyr)
library(tibble)


draw_heatmap <- function(df, type_label) {
  mat <- df %>%
    group_by(Population, Genus) %>%
    summarize(abundance = sum(total_abundance), .groups = "drop") %>%
    pivot_wider(names_from = Genus, values_from = abundance, values_fill = 0) %>%
    column_to_rownames("Population") %>%
    as.matrix()

  # Convert to relative abundance
  mat_rel <- sweep(mat, 1, rowSums(mat), FUN = "/")

  # Label values
  cell_labels <- matrix(sprintf("%.2f", mat_rel),
                        nrow = nrow(mat_rel),
                        ncol = ncol(mat_rel),
                        dimnames = dimnames(mat_rel))

  # Create a custom color palette: white for 0, gradient for > 0
  library(RColorBrewer)
  palette <- colorRampPalette(c("white", brewer.pal(9, "YlOrRd")))(100)

  # Create breaks so that 0 gets its own color (white)
  breaks <- c(0, seq(0.00001, 1, length.out = 100))

  # Plot with custom settings
  pheatmap(mat_rel,
           cluster_rows = TRUE,
           cluster_cols = TRUE,
           display_numbers = cell_labels,
           number_color = "black",
           main = paste(type_label, "Pathogens (Relative Abundance)"),
           fontsize = 10,
           angle_col = 45,
           color = palette,
           breaks = breaks)
}

# Plot! 
draw_heatmap(pathogen_abundance_all %>% filter(Type == "Fungi"), "Fungal")
draw_heatmap(pathogen_abundance_all %>% filter(Type == "Bacteria"), "Bacterial")
# draw_heatmap(pathogen_abundance_all %>% filter(Type == "Virus"), "Viral")


##### What proportion of all detected microbes are potential pathogens?

# Normalize genus name
abundance_with_genus <- abundance_clean %>%
  mutate(Genus = stringr::str_to_title(word(name, 1)))

# Add Type (Fungi/Bacteria) where matching known pathogens
abundance_tagged_type <- abundance_with_genus %>%
  left_join(pathogen_classification, by = c("Genus" = "name")) %>%
  mutate(Type = ifelse(is.na(Type), "Non-pathogen", Type))


# Summarize abundance by Population and Pathogen Type
pathogen_type_prop <- abundance_tagged_type %>%
  group_by(Population, Type) %>%
  summarize(total_abundance = sum(Abundance), .groups = "drop") %>%
  group_by(Population) %>%
  mutate(proportion = total_abundance / sum(total_abundance))

# Plot stacked bars by pathogen type
ggplot(pathogen_type_prop %>% filter(Type %in% c("Fungi", "Bacteria", "Non-pathogen")),
       aes(x = Population, y = proportion, fill = Type)) +
  geom_bar(stat = "identity") +
  theme_minimal() +
  labs(title = "Proportion of Fungal, Bacterial, and Non-Pathogens by Population",
       y = "Proportion of Total Abundance", x = "Population") +
  scale_fill_manual(values = c("Fungi" = "#D55E00", "Bacteria" = "#0072B2", "Non-pathogen" = "gray80")) +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))
```
