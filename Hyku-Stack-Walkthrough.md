This guide assumes you are starting with a Hyku tenant named ".

## Goals:

* Understand the way an item in Hyku is represented, by seeing it
  * Displayed in the **User Interface**,
  * Accessed in the application **Code**
  * Stored in **Postgress**
  * Indexed in **Solr**

## Lesson Setup
If you've just finished the previous lesson, you're ready to start the lesson.

If you need to restart your application:
* Make sure Docker is running
* Open a terminal window and go to the `pitt2025` directory
* Start the local networking proxy `sc proxy up`
* Start your Hyku containers `sc up`

> **NOTES:**
> This lesson assumes the following values, if you used
> * Account CName: **sandbox-pitt2025.localhost.direct**
> * Tenant (UUID): **31717bac-70d8-47fe-a73b-026eb4edf540**
>
> If you had different values in the previous lesson, please substitute them as appropriate

## Lesson

1. Inspect an empty repository
You rarely see this in the real world...
    * **User Interface:** go to https://sandbox-pitt2025.localhost.direct, click on the blue search button labeled `Go`
        *you should see a message like "No results found for your search"*
    * **Rails Console:** in a new terminal window from the **pitt2025** working directory
        1. `sc console` to start the rails console
        1. `switch!('sandbox')` to choose your tenant
        1. `Hyrax.query_service.find_all_of_model(model: Image).count` to get a count of the Images in the repository
        1. `Hyrax.query_service.find_all_of_model(model: Collection).count` to count Collections

        *How many of Images were there? How many Collections*

    * **Postgres:** in a new terminal window from the **pitt2025** working directory, 
        1. `sc sh` to get to the shell of your web application
        1. `rails dbconsole` to start the database console.
        1. Enter the password "**DatabaseFTW**". 
        1. `SELECT id, internal_resource, created_at, metadata FROM "31717bac-70d8-47fe-a73b-026eb4edf540"."orm_resources";` to search for objects in your tenant database.

        *How many objects do you see? What do they look like?*

    * **Solr:** go to https://solr-pitt2025.localhost.direct/solr/#/31717bac-70d8-47fe-a73b-026eb4edf540_shard1_replica_n1/core-overview  
      (user: *solr*; password: *SolrRocks*)  
        *What is the document count under "Statistics" - what shows up when you [search Solr](https://solr-pitt2025.localhost.direct/solr/#/31717bac-70d8-47fe-a73b-026eb4edf540/query)?*

2. Add an item via the Administrator Dashboard

   1. Visit the dashboard at https://sandbox-pitt2025.localhost.direct/dashboard?locale=en
   2. Click on **Works** in the left-side navigation bar
   3. Click on the **Add New Work** button at the right side of the screen
   4. Select the **Image** radio button and click on the **Create New Work** button
   5. Fill in the required fields
   6. Add a file by clicking on the **Files** tab, clicking the **+ Add Files...** buton, and chosing a file (or use this one: 
<img width="46" height="32" alt="Hydra-PNG" src="https://github.com/user-attachments/assets/0660a12c-66eb-46ba-bce8-37638a8823b2" />)
   7. Check the deposit agreement checkbox in the dialog at the right of the screen and click on the **Save** button

3. Now that you have something in your repository, let's take a look at it
    * **User Interface:** go to https://sandbox-pitt2025.localhost.direct, click on the blue search button labeled `Go`

        *You should see your newly deposited item.*

    * **Rails Console:** from the **pitt2025** working directory
        1. `sc console` to start the rails console
        1. `switch!('sandbox')` to choose your tenant
        1. `Hyrax.query_service.find_all_of_model(model: ImageResource).count` to get a count of the Images in the repository
        1. `Hyrax.query_service.find_all_of_model(model: Collection).count` to count Collections

        *Image count should now be 1; we still don't have any collections.*

     * **Postgres:** from the **pitt2025** working directory, 
        1. `sc sh` to get to the shell of your web application
        1. `rails dbconsole` to start the database console.
        1. Enter the password "**DatabaseFTW**". 
        1. `SELECT id, internal_resource, created_at, metadata FROM "31717bac-70d8-47fe-a73b-026eb4edf540"."orm_resources";` to search for objects in your tenant database.

        *How have things changed since step 1? What's new?*

    * **Solr:** go to https://solr-pitt2025.localhost.direct/solr/#/31717bac-70d8-47fe-a73b-026eb4edf540_shard1_replica_n1/core-overview  
      (user: *solr*; password: *SolrRocks*)  
        *What is the document count under "Statistics" - what shows up when you [search Solr](https://solr-pitt2025.localhost.direct/solr/#/31717bac-70d8-47fe-a73b-026eb4edf540/query)?*

4. Finding a work by its identifier
    * **User Interface:** go to http://localhost:3000/concern/images/IDENTIFIER

    * **Rails Console:** `Hyrax.query_service.find_by(id: IDENTIFIER)`

    * **Postgres:** `SELECT internal_resource, metadata FROM "31717bac-70d8-47fe-a73b-026eb4edf540"."orm_resources" WHERE id = 'IDENTIFIER`

    * **Solr:** go to https://solr-pitt2025.localhost.direct/solr/#/31717bac-70d8-47fe-a73b-026eb4edf540/query, enter `id:IOENTIFIER` in the `q` field and click the "Execute Query" button

## Exercises
1. Add an optional field using the **User Interface**
    * Verify the change in the **Code**.  *HINT* use the ID in the url and use it to find the item using the console.
    You might need to use the `.reload` method on your work to refresh attributes in memory.
    * Verify the change in **Postgres**.
    * Verify the change in **Solr**.

1. What other fields are available? Does what you see in the **User Interface** match the code at [hyrax/basic_metadata.rb](https://github.com/samvera/hyrax/blob/master/app/models/concerns/hyrax/basic_metadata.rb)?
Also see: [https://github.com/no-reply/sufia-profile/blob/master/profile.md](https://github.com/no-reply/sufia-profile/blob/master/profile.md)

1. What happens when you add multiple entries for a field?

1. What happens when you remove all the entries for a field?

1. Add a second description using the console. *HINT* you'll need to use the `.save` method to make changes in memory persist to Solr and Postgres.
    * Verify the change in the **User Interface**.
    * Verify the change in **Postgres**.
    * Verify the change in **Solr**.

1. Create an empty Collection using the **User Interface**
    * Verify that `Collection.count` has changed in the rails console
    * What does the collection look like in **Code**?
    * What does the collection look like in **Fedora**?
    * What does the collection look like in **Solr**?

1. Add a new Work to your collection using the **User Interface**
    * What does the Work look like in **CODE**
    * What does the collection look like now in **Code**?
    * What does the collection look like now in **Fedora**?
    * What does the collection look like now in **Solr**?
    * What does the Work look like in **Solr**?

1. Attach and image to an Work using the UI.  Then look at FileSets (`#members`) and Files (`#members.first.file_ids`) in the Rails console (**NOTE**: the `#file_ids` method may be called on a `FileSet` instance)
    1. Find the original `file_name`
    1. Display the `width`, `height`, `color_space`, `profile_name`, `size`, `mime_type`, `fits_version`
    1. Inspect the content
    1. Show predicate mappings inherited from `Hydra::Works::Characterization::ImageSchema`
    https://github.com/samvera/hydra-works/blob/master/lib/hydra/works/characterization/schema/image_schema.rb

