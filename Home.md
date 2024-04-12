# ROADMAP

### A) Parsing sample data
1) Read data contained in the sample JSON file
2) Parse it to only keep entries from Youtube Music
3) Write the filtered data to a new JSON file ( JSON item format: {"header": "", "url": ""} )

### B) Scrapy Project
1) Install Scrapy and set up basic Scrapy project (https://scrapy.org/)
2) Configure Scrapy spider to dynamically set all urls from the new JSON file obtained in A as its "start_urls" attribute (https://docs.scrapy.org/en/latest/topics/spiders.html?highlight=start_urls#scrapy.Spider.start_urls)
3) Determine Xpath or CSS selectors to identify the following data from a Youtube Music page : "artist name", "track name" (https://docs.scrapy.org/en/latest/topics/selectors.html?highlight=selectors)
4) Write parse function of the Scrapy spider to extract the "artist name" and "track name" data for every url, using the selectors above (https://docs.scrapy.org/en/latest/topics/spiders.html?highlight=parse#scrapy.Spider.parse)
3) Use the Scrapy "pipeline" feature to write the data to a new file (https://docs.scrapy.org/en/latest/topics/item-pipeline.html)

### C) Integrate ScrapeOps to Scrapy
A) Configure scrapy middlewares and settings to integrate ScrapeOps (https://scrapeops.io/docs/proxy-aggregator/integration-examples/python-scrapy-example/#proxy-middleware)


