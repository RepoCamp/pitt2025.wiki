## Goals:

* Understand what [Samvera Flexible Metadata](https://samvera.atlassian.net/wiki/x/BYCdyQ) is and how incorporates into Hyrax & Hyku
  * Understand the default metadata profile provided with Hyku (beginning in v6.2.0)
  * Modify and apply an updated metadata profile
  * Flexible Metadata vs. Hard-coded schemas
  * Know where to find additional information about configuration options

## Lesson Setup
If you are completing the lessons in order during the workshop, your system should be all ready. If you're completing this lesson on it's own, please complete the same [Lesson Setup](https://github.com/RepoCamp/pitt2025/wiki/Hyku-Stack-Walkthrough#lesson-setup) as the previous lessons. 

## Lesson

1. View the default metadata profile included with Hyku
    1. Go to the **Dashboard** of your repository. - e.g. https://sandbox-pitt2025.localhost.direct/dashboard
    1. Click on the **Metadata Profiles** link at the bottom of the left navigation menu.
    1. Click on the <img width="20" height="20" alt="image" src="https://github.com/user-attachments/assets/e31a304a-509e-4f8a-8159-7923fc58417d" /> (Download) action for the displayed metadata profile.
    1. Open the file in your editor.  <br/><br/>
    
    * *Does the file match what you see at https://github.com/samvera/hyku/blob/v6.2.0.rc3/config/metadata_profiles/m3_profile.yaml?*
    * *What kinds of settings are available for a property?*
    * *How do you indicate a required field?*
    * *What is cardinality?*

1. Apply an updated metadata profile
    1. Start with the file you downloaded in the last step. (`metadtata-profile-v.1.yml`)
    1. Re-order properties to `title`, `creator`, `publisher`, `date_created`, `date_modified`, `abstract`, `description`,  `keyword`, `subject`, followed by all the other properties in their existing order.
    1. At the top of the file, update the following fields:
        * `date_modified`: *today's date*
        * `type`: **Reordered Hyku Profile**
        * `version`: **1.1**
    1. Save your file as **`metadata-profile-v.1.1.yml`**.
    1. In the **Metadtata Profiles** section of the dashboard, click on the **Import Profile** button.
    1. Select your new profile and click on the **Import** button. 
    1. Go to your search results. e.g. https://sandbox-pitt2025.localhost.direct/catalog?utf8=%E2%9C%93&locale=en&search_field=all_fields&q=
    1. Click on the first item in the search results. *Has the property order changed?*
    1. Click on the **Edit** button on the work view. *Notice the 'Create on Version' and 'Version After Save'*
    1. Click on the **Save Changes** button. <br/><br/>
    
    * *What did you have to do to make the property changes display when viewing an item?*
    * *Did the field order change in the search results view?*

## Discussion Questions
1. How is this process different from the legacy method of describing metadata? e.g. (old school) https://github.com/curationexperts/laevigata/blob/main/app/models/etd.rb#L169-L269 *-or-* (fancy) https://github.com/curationexperts/cypripedium/blob/v6.4.2/app/models/concerns/cypripedium/metadata.rb
1. What are the advantages of flexible metadata?
1. What other configuration options are available? (see the [flexible metadata documentation](https://samvera.atlassian.net/wiki/spaces/hyraxdocs/pages/3382542341/Flexible+Metadata))
1. What other details might you commonly modify besides just re-ordering?

## Exercises
1. Add a new field to the metadata profile.

    Our sample CSV data includes a field called `issue_number` that was not imported. 
    1. What would you do if you wanted to import this field as a string?
    1. What would you need to do if you want to import separate values for Issue Number and Volume Number?

1. Add an `alternate_titles` field and make the `title` field singular.

1. Add a `date_label` field, and change `date_created` to an iso8601 compabible date. *Why might you want to do this?*


