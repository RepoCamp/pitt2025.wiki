### Goals
  * Understand what a Test Driven Development workflow is
  * Add a new field to hold the year for each work
    * Add (*failing*) tests to ensure that an integer year value is indexed for each work
    * Add code to make the tests pass
    * Add (*failing*) tests to handle edge cases - e.g. date_created = '198x'
    * Add code to make the tests pass


## Setup

If you are completing the lessons in order during the workshop, your system should be all ready. If you're completing this lesson on it's own, please complete the same [Lesson Setup](https://github.com/RepoCamp/pitt2025/wiki/Hyku-Stack-Walkthrough#lesson-setup) used for other lessons. 

### (OPTIONAL) Save any current changes

If you have changes in your current branch -- you can check on this via `git status` -- you'll want to save those before starting this lesson (which uses a separate branch):  
   ```bash
   git checkout -b work_in_progress
   git add .
   git commit -m 'checkpoint before beginning first metadata lesson'
   ```

### Check out working branch

```
git checkout add_field_lesson_start
git checkout -b update_indexing
```

> NOTE: If you make experimental changes and want to get back to the minimal code state 
> necessary to run this lesson, you can check out the starting code out again using the command above.

## Lesson

### Feature Request

Users have indiicated they would like to be able to search for items by a date range like the one at https://digital.library.emory.edu/.
<img width="274" height="333" alt="image" src="https://github.com/user-attachments/assets/3be65a48-ceaa-4de2-9b5b-609b545b7628" />

This feature is supported by the [Blacklight Range Limit gem](https://github.com/projectblacklight/blacklight_range_limit). Take a few minutes to read the ReadMe about how this gem works.

1. It's often useful to find an existing test to help us understand how we might want to structure our work. In our case, Hyrax automatically populated the `date_uploaded` field when a new work is created. This might provide some useful breadcrumbs.
    1. Search the Hyrax repo for references to `date_created` - i.e. 
       https://github.com/search?q=repo%3Asamvera%2Fhyrax%20date_created&type=code
    1. We're looking for tests, so we're probably interested in files in the `spec` directory. Here are some that look promising:
        * https://github.com/samvera/hyrax/blob/hyrax-v5.2.0/spec/models/generic_work_spec.rb#L120-L122
        * https://github.com/samvera/hyrax/blob/hyrax-v5.2.0/spec/indexers/hyrax/indexers/resource_indexer_spec.rb#L72-L80
        * https://github.com/samvera/hyrax/blob/hyrax-v5.2.0/spec/models/solr_document_spec.rb#L23-L36
        * https://github.com/samvera/hyrax/blob/hyrax-v5.2.0/spec/hyrax/schema_spec.rb#L18-L22

    *Paraphrase in your own words what each of these tests do. Which might be most relevant to us?*

1. Add a new indexing feature - here's a sample for a slightly different use case https://github.com/curationexperts/cypripedium/commit/0a9b59d797805c500490b6853c503b911495c429 
    1. Write the simplest test you can
    1. Run it to make sure it fails
    1. Write the code to make it run
    1. Test it locally
    1. Make a Pull Request


1. Add some tests for edge cases - here's some real world examples from another project.  
    https://github.com/curationexperts/cypripedium/blob/v6.4.2/spec/indexers/cypripedium_indexer_spec.rb#L124-L193


> # Got to here updating

### Add a metadata field

An Image, in addition to title, creator, keyword, and the metadata fields that are common
to all Hyrax objects, also has some Image specific metadata we'd like to track. For our image,
we want to save the year, size (original physical dimensions), and latitude and longitude if
they are available. Because Fedora 4 stores content as linked data, we need both the name of the field we want to add, and the linked data predicate we want to use to store it. In this example, we're going to add:

  * year: http://www.europeana.eu/schemas/edm/year (RDF::Vocab::EDM.year)
  * extent: http://purl.org/dc/terms/extent (RDF::Vocab::DC.extent)
  * latitude:  http://www.w3.org/2003/12/exif/ns#gpsLatitude (RDF::Vocab::EXIF.gpsLatitude)
  * longitude: http://www.w3.org/2003/12/exif/ns#gpsLongitude (RDF::Vocab::EXIF.gpsLongitude)

#### Add a new metadata field to our feature spec

  1. Add these lines to `spec/features/create_image_spec.rb` after the copyright selection:
  ```ruby
  click_link("Additional fields")
  fill_in "Year", with: "2005"
  ```
  2. Run your test suite again. It will fail with the error:
  ```sh
  $ rails ci # or rails spec

  . . . 

  Failure/Error: fill_in 'Year', with: '2005'

  Capybara::ElementNotFound
    Unable to find visible field "Year" that is not disabled
  ```

#### Add a new metadata field to our model

Recall that Rails uses the MVC (model/view/controller) pattern. In order to add
a field to our object, we first need to add it to the Image model.

So far we've only been writing **feature** specs, also sometimes called integration tests.
These are a kind of automated test that exercises many parts of the application at once.
For example, our `create_image_spec` feature is testing whether:

  1. we can create a user and log in
  2. a logged in user can access the new Image url
  3. the expected fields are present on that page
  4. a file can be attached
  5. an Image can be submitted without error given a set of metadata and a file
  6. a new page will be displayed saying the Image has been submitted
  7. that new page will contain the expected metadata

In contrast, we are now going to write a **unit test**, which will only test one thing:
Whether the Image model has a year field.

  1. Open `spec/models/image_spec.rb`. Notice that this is a stub test that was auto-generated
  when we created our Image work type. Replace lines 6 - 8 (the `it "has tests" do` bits inside the `RSpec.describe` block) with this:
  ```ruby
    describe "#year" do
      context "with a new Image" do
        it "has no year value when it is first created" do
          image = Image.new
          expect(image.year).to be_empty
        end
      end

      context "with an Image that has a year defined" do
        it "can set and retrieve a year value" do
          image = Image.new
          image.year = ["2005"]
          expect(image.year).to eq(["2005"])
        end
      end
    end
  ```

  2. Run your Image spec again (`rspec spec/models/image_spec.rb`) . Now you have three failing tests! Our unit tests are
  failing with an error something like `NoMethodError: undefined method 'year'`  

  3. Edit `app/models/image.rb` and add this line at the bottom of the class block, but *before* the line that says `  include ::Hyrax::BasicMetadata`:
  ```ruby
  property :year, predicate: "http://www.europeana.eu/schemas/edm/year"

  ```

  4. Run your Image spec again. Now your unit test should pass. However, your feature test is still failing.

#### Add a new metadata field to our form

At this point, our Image model has the field we want to add but that field isn't being shown on our new Image form.

  1. As before, we will add our test first. Edit `spec/forms/hyrax/image_form_spec.rb` and replace the parts inside the `Rspec.describe` block with:
  ```ruby
    subject { form }
    let(:image)    { Image.new }
    let(:ability) { Ability.new(nil) }
    let(:request) { nil }
    let(:form)    { described_class.new(image, ability, request) }
    it "has the expected terms" do
      expect(form.terms).to include(:title)
      expect(form.terms).to include(:year)
    end
  ```
  2. Run your test suite and notice that the image_form_spec is now failing:
  ```
  Failure/Error: expect(form.terms).to include(:year)
  ```
  3. Edit `app/forms/hyrax/image_form.rb` and add this line:
  ```ruby
  self.terms += [:year]
  ```
  4. Run your test suite again (`rake spec`) and all your tests, including your feature test, should now pass.

### Pair exercise (time allowing)

We have a feature request to suppress display of this field on the search result (catalog) and 
item-level (show) views. How would you implement code to respond to these requests.

**For discussion:**
 
  * What is the difference between feature tests and unit tests?
  * What kind of tests did we add?
  * How are the model test and the form test different? How are they the same?
  * When does it make sense to add tests for flexible metadata: never, always, sometimes?
  * What is Capybara?
  
  * This lesson represents a realistic use case. Let's look at [a related ticket in our issue tracker](https://github.com/curationexperts/laevigata/issues/27).
  * What makes a good ticket?
  * How do metadata decisions get made?
  * How do you track them? See, *e.g.*, this [spreadsheet from the Metadata Interest Working Group](https://docs.google.com/spreadsheets/d/13Y8iEqT2daThb6qqeKSsmZFKbPeDHhWGxXzfJWUAFSQ/edit#gid=854977831)
  * Could you version control your flexible metadata profile?
