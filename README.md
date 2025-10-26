# Apache Beam Core Features Demo

This project demonstrates the core features of Apache Beam using Python in a Jupyter notebook environment. The demonstration includes a practical example of processing a synthetic purchases dataset using various Apache Beam transformations and concepts.

## Overview

The project consists of a Jupyter notebook (`apache_beam_core_demo.ipynb`) that showcases the following Apache Beam features:

1. **Pipeline I/O Operations**
   - Reading from text files (`ReadFromText`)
   - Writing to text files (`WriteToText`)

2. **Basic Transformations**
   - ParDo: Custom `DoFn` for timestamp attachment
   - Map and Filter operations
   - Partition operations
   - Windowing with fixed-time windows
   - Per-key aggregation

3. **Custom Components**
   - Composite transform implementation
   - Custom DoFn for event-time processing

## Dataset

The demonstration uses a synthetic purchases dataset with the following structure:
- event_time: Timestamp in 'YYYY-MM-DD HH:MM:SS' format
- user_id: User identifier
- amount: Purchase amount
- category: Purchase category (books, electronics, groceries, sports)

## Key Features Demonstrated

1. **Data Parsing and Cleaning**
   - CSV parsing with field type conversion
   - Whitespace stripping
   - Empty record filtering

2. **Data Enrichment**
   - Timestamp attachment to records
   - Computed fields (e.g., amount with tax)
   - Negative amount filtering

3. **Data Partitioning**
   - Amount-based partitioning (low, mid, high)
   - Separate output files for each partition

4. **Time-Based Processing**
   - 60-second fixed windows
   - Per-user amount aggregation within windows
   - Windowed results formatting with time information

## Requirements

- Python 3.x
- Apache Beam
- Jupyter Notebook

## Setup

1. Install Apache Beam:
```bash
pip install apache-beam
```

2. Open the Jupyter notebook:
```bash
jupyter notebook apache_beam_core_demo.ipynb
```

## Output Structure

The pipeline generates multiple output files in the `/content/output` directory:
- `low.txt`: Purchases with amounts < $50
- `mid.txt`: Purchases with amounts $50-$100
- `high.txt`: Purchases with amounts > $100
- `windowed_sums.txt`: Per-user purchase totals in 60-second windows

## Pipeline Structure

1. **Input**: Read CSV data
2. **Parse & Clean**: Convert to structured records
3. **Enrich**: Add computed fields
4. **Timestamp**: Attach event times
5. **Process**: 
   - Partition by amount
   - Window by time
   - Aggregate per user
6. **Output**: Write multiple result files

## Notes

- The pipeline uses the DirectRunner for local execution
- Event timestamps are extracted from the 'event_time' field
- All monetary values are processed as floating-point numbers
- The example includes proper error handling and data validation