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
    * **Rails Console:** in a new terminal window from the **pitt2025** working directory, start the rails console using `sc console`, then choose your tenant using `switch!(Account.find_by(name: 'sandbox'))`, then enter `Image.count`, then `Collection.count`
        *both should return 0*
    * **Postgres:** go to https://fcrepo-pitt2025.localhost.direct/rest/
        *check the number of children - what does it look like they are?*
    * **Solr:** go to https://solr-pitt2025.localhost.direct/solr/#/hydra-development_shard1_replica_n1/core-overview (user: *solr*; password: *SolrRocks*)  
        *note the document counts under "Statistics" - what shows up when you [search Solr](https://solr:SolrRocks@solr-pitt2025.localhost.direct/solr/#/hydra-development/query)?*

2. Add an item via the Administrator Dashboard

   1. Visit the dashboard at https://sandbox-pitt2025.localhost.direct/dashboard?locale=en
   2. Click on **Works** in the left-side navigation bar
   3. Click on the **Add New Work** button at the right side of the screen
   4. Select the **Image** radio button and click on the **Create New Work** button
   5. Fill in the required fields
   6. Add a file by clicking on the **Files** tab, clicking the **+ Add Files...** buton, and chosing a file (or use this one: 
<img width="46" height="32" alt="Hydra-PNG" src="https://github.com/user-attachments/assets/0660a12c-66eb-46ba-bce8-37638a8823b2" />)
   7. Check the deposit agreement checkbox in the dialog at the right of the screen and click on the **Save** button

3. Inspect an item in the repository
    * **User Interface:** go to https://sandbox-pitt2025.localhost.direct, click on the blue search button labeled `Go`
        *you should see your newly deposited item*
    * **Rails Console:** from the **pitt2025** working directory, start the rails console using `sc console`, then choose your tenant using `switch!(Account.find_by(name: 'sandbox'))`, then enter `Image.count`, then `Collection.count`
        *Image count should now be 1, we still don't have any collections*
    * **Postgres:** go to https://fcrepo-pitt2025.localhost.direct/rest/
        *check the number of children - what does it look like they are?*
    * **Solr:** go to https://solr-pitt2025.localhost.direct/solr/#/hydra-development_shard1_replica_n1/core-overview (user: *solr*; password: *SolrRocks*)  
        *note the document counts under "Statistics" - what shows up when you [search Solr](https://solr:SolrRocks@solr-pitt2025.localhost.direct/solr/#/hydra-development/query)?*



