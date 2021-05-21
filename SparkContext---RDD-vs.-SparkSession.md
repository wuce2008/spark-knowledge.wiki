I am a beginner of Spark and pyspark. When I try to create a dataframe or dataset, I always see some code like 

`sc = SparkContext.getOrCreate()`

or 

```

spark = SparkSession \

    .builder \

    .appName("Python Spark SQL basic example") \

    .config("spark.some.config.option", "some-value") \

    .getOrCreate()

```

And I am doing some research on the 2 packages.

