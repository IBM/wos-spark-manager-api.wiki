# IBM Watson OpenScale - Batch Models Support - Spark Manager Application


[IBM Watson OpenScale](https://cloud.ibm.com/docs/ai-openscale) tracks and measures outcomes from your AI models, and helps ensure they remain fair, explainable, and compliant wherever your models were built or are running. Watson OpenScale also detects and helps correct the drift in accuracy when an AI model is in production.

Watson OpenScale can process millions of transactions without bringing the data into the Watson OpenScale datamart. To enable this feature, you must configure Watson OpenScale to work in batch mode by connecting a custom Watson OpenScale machine learning engine to an Apache Hive database and an Apache Spark analytics engine. 

Because of the size of datasets to be processed, Watson OpenScale supports monitoring batch models by using Spark jobs. You can choose a Spark engine that is part of the Cloud Pak for Data environment or an external Hadoop Ecosystem.

For an external Spark engine, you must meet certain requirements. When you choose a custom Spark engine that is external to Cloud Pak for Data, setting up this Spark Manager Application is one of the pre-requisites.


### Table of contents

* [Requirements](Requirements)
* [Installing dependencies](Packaging-and-Uploading-IBM-Watson-OpenScale-Spark-Job-dependencies)
* [Packaging](Packing-the-application-into-a-docker-image)
* [Running](Running-the-application)