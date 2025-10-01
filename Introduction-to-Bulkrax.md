## Goals:

* Understand how [Bulkrax](https://github.com/samvera/bulkrax) integrates with Hyrax & Hyku to support bulk ingest:
  * Bulkrax vs. Single Item UI
  * Export & Import functionality
  * Metadata handling
  * Content handling

## Lesson Setup
If you are completing the lessons in order during the workshop, your system should be all ready. If you're completing this lesson on it's own, please complete the same [Lesson Setup](https://github.com/RepoCamp/pitt2025/wiki/Hyku-Stack-Walkthrough#lesson-setup) as the previous lessons. You may also find it useful to complete the [Hyku Stack Walkthrough](https://github.com/RepoCamp/pitt2025/wiki/Hyku-Stack-Walkthrough) lesson for a deeper understanding of how bulk operations compare to single item editing in your browser.

## Lesson

1. Import some sample works
    1. Download a local copy of the Sample CSV at https://github.com/RepoCamp/pitt2025/blob/main/spec/fixtures/files/rdb_sample.csv
    1. Login to your sandbox repository as an administrator
    1. Click on the "**Importers**" link in the left dashboard naviagtion menu
    1. Click on the "**New**" button to start setting up a new import
    1. Set the importer options as follows
        * Name: **Sample Data**
        * Administrative Set: **Default Admin Set**
        * Frequency: **Once (on save)**
        * Limit: *leave blank (for all records)*
        * Parser: **CSV - Comma Separated Values**
        * Default Visibility: **Public**
        * Rights Statement: **Copyright Not Evaluated**
        * Override rights statement: *leave unchecked*
    1. Click the "**Upload a File**" radio button, and click the "**+ Add Files**" button
    1. Select the file you downloaded in the initial step ("rdb_sample.csv") and click the "**Open**" button
    1. Click the "**Create and Import**" button near the bottom right of the page
    1. Once your screen refreshes, click on your import (the "**Sample Data**" link)

    *What kind of information do you see about your import? Can you search for works in your repository?*

1. Explore the new works in the UI
    1. What do you see in the admin **Dashboard** under the "**Works**" section?
    1. Try searching for a work from the homepage.
    
    *What metadata got imported?

1. Export some sample works
    1. Login to your sandbox repository as an administrator.
    1. Click on the "**Exporters**" link in the left dashboard naviagtion menu.
    1. Click on the "**New**" button to start setting up a new import.
    1. Set the New Exporter options as follows:
        * Name: **First CSV Exporter**
        * Type of Export: **Metadata Only**
        * Export From: **All**
        * Limit: *leave blank (for all records)*
        * Include Generated Metadata: *leave unchecked*
        * Include Thumbnails: *leave unchecked*
        * Filter By Date: *leave unchecked*
        * Status: **leave blank**
        * Export Format: **CSV - Comma Separated Values**
    1. Click the "**Create and Export**" button.
    1. Refresh your page until the export status says "Completed".
    1. Download and unzip the export file.

    *What do you see in the exported CSV file? How is it similar or different from what shows up in the UI?*

## Discussion Questions
1. What fields were not imported from the CSV? Why?
1. What information tells you that an import is done?
1. Why do some works have thumbnails and others have a generic icon?
1. How are multi-valued fields handled in the CSV? In the import samples? In the export samples?

## Exercises
1. Create a CSV that creates collections and adds the imported works to the appropriate collection
    * Use the "series" column in this sample as your collection names: 
    * See the [Instructions for importing CSV Collections](https://github.com/samvera/bulkrax/wiki/CSV-Importer#collections) for examples of how to structure your CSV.

1. Using your export file as a template, create a new CSV to import with 1 to 3 works from your own digital collections. (Or use these images from the [Cathedral of Learning](https://digital.library.pitt.edu/islandora/search/catch_all_fields_mt%3A%28cathedral%5C%20of%5C%20learning%29?islandora_solr_search_navigation=0&f%5B0%5D=mods_typeOfResource_ms%3A%22still%5C%20image%22&f%5B1%5D=mods_relatedItem_host_titleInfo_title_ms%3A%22University%5C%20of%5C%20Pittsburgh%5C%20Historic%5C%20Photographs%2C%5C%201884%5C-present%22). )

1. Try importing a CSV without a ""**source_identifier**" column (e.g. rename it) or with blank titles for some works.
    * Where and when do any errors show up?

