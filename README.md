# Cloud Log Monitor & Alert System

## Overview
This project simulates a DevOps log monitoring system similar to AWS CloudWatch.

## Features
- Log ingestion and parsing
- Anomaly detection using sliding window
- Alert reporting
- CLI support using argparse
- JSON export for cloud-like integration
- Retry mechanism for fault tolerance

## How to Run
python log_monitor.py --file sample.log --window 5 --threshold 3

## Design Decisions
- Used modular functions for readability and scalability
- Sliding window approach for real-time anomaly detection
- Counter used for efficient aggregation
- Retry logic ensures robustness in production scenarios
- JSON export simulates cloud storage (e.g., AWS S3)# cloud-log-monitor
