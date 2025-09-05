This guide assumes you are starting with a Hyku tenant named ".

## Goals:

* Understand the way an item in Hyku is represented, by seeing it
  * Displayed in the **User Interface**,
  * Accessed in the application **Code**
  * Indexed in **Solr**
  * Stored in **Postgress**

## Lesson Setup
If you've just finished the previous lesson, you're ready to start the lesson.

If you need to restart your application:
* Make sure Docker is running
* Open a terminal window and go to the `pitt2025` directory
* Start the local networking proxy `sc proxy up`
* Start your Hyku containers `sc up`

## Lesson

1. Inspect an empty repository
You rarely see this in the real world...
    * **User Interface:** go to https://sandbox-pitt2025.localhost.direct, click on the blue search button labeled `Go`
        *you should see a message like "No results found for your search"*
    * **Code:** in a new terminal window, `rails console`, then enter `Image.count`, then `Collection.count`
        *both should return 0*
    * **Fedora:** go to [http://localhost:8984/rest/dev](http://localhost:8984/rest/dev)
        *check the number of children - what does it look like they are?*
    * **Solr:** go to [http://localhost:8983/solr/#/hydra-development](http://localhost:8983/solr/#/hydra-development)
        *note the document counts under "Statistics" - what shows up when you [search Solr](http://localhost:8983/solr/hydra-development/select?indent=on&q=*:*&wt=json)?*



