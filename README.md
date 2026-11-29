> [!NOTE]
> **Historical Project — No Longer Maintained (Archiving)**
>
> **PSITools** (Page Speed Insight tools) is a historical 2014 collection of scripts and tools for running PageSpeed Insights checks across lists of URLs and generating result tables and pages. It is no longer actively maintained and is being archived for historical reference only.

---

# Page Speed Insight tools

A small collection of tools that I am writing to help developers monitor
their sites pages speed scores and analyse them at scale.

The quickest way to get started is to run `make mergepsi` that will run all the tests that are in the system.

## Run across custom list of sites

To generate the markdown results run:

`cat your_custom_list_of_urls | ./run.py | ./generate-table.py > output`

## Run across alexa top 10

`cat source/alexa-top-10 | ./run.py | ./generate-table.py > output`
