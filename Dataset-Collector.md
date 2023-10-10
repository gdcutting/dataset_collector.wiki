Welcome to the dataset_collector wiki.

This project is still in the ideation phase. 

Here is what I am currently thinking this should look like:
- OOP python app that lets the user search and download from multiple data sources (kaggle, openml, worldbank [any data site that has an API])
- uploads to a repo or bucket of choice (pick the two or three most important - github, google drive or cloud storage, aws s3)
- perhaps the initial version runs in a CLI mode or with a text interface
- in the next version, add a lightweight web app using flask and vue.js/tailwind (thanks keith!)
- use sqlite to keep it simple

Part of the goal here is to automate GitHub commits (ahem) but probably the best approach is to get the downloader working with multiple sources and a basic search-type feature and then get the uploader working from there.