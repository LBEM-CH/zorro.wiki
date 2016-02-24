Zorro/Automator can keep up with automated data collection (approximately 700 x 5.0 GByte image stacks per day when using Latitude-S) if you design your pipeline well.

Zorro/Automator is designed to work with automatic data compression using one of lbzip2/pigz/7z.  All of these are parallelized compression programs that can compress and decompress data quickly. At some point we may go to `blosc` data compression.  Data compression relies on repeated elements, so floating-point data is harder to compress than intergers.  **However we don't want to round to the nearest electron on counting detectors because the gain reference normalization will be lost!**  If your data is rounded to the nearest 0.01 of an electron  you can expect compression ratios of about x3.5, which means your data storage costs will be 350 % lower.  

# Network

# Cluster

# Cache Storage

