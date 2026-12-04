# trimet-dataeng-project
Daily data pipeline for TriMet bus data on GCP: publishers pull BreadCrumb and StopEvent records from the BusData API into Pub/Sub, and subscribers archive them to compressed daily backups and validate, transform and load them into PostgreSQL for analysis.
