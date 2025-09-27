## Goals

  * Set up the application for RSpec
  * Run the local test suite

## Lesson Setup

If you are completing the lessons in order during the workshop, your system should be all ready.  If you're completing this lesson on it's own, please complete the same [Lesson Setup](https://github.com/RepoCamp/pitt2025/wiki/Hyku-Stack-Walkthrough#lesson-setup) as the previous lesson.

## Set up RSpec

In this workshop, we're going to follow the practices recommended by [Test Driven Development](https://en.wikipedia.org/wiki/Test-driven_development). That means we're going to be writing automated tests for each new feature we develop. In order to do that, we first need to set up an automated test suite.

The Samvera community tends to use [RSpec](http://rspec.info/) for testing rails applications. Hyku & HykuKnapsack come with a complete test suite ready-to-run. We'll run these tests first. Later we can add our own new tests for new features we develop.

1. Run a single test
    ```
    sc bundle_exec rspec ../spec/hyku_knapsack/application_spec.rb
    ```

    *What do the different parts of the command do?*

1. Run the full test suite 
    ```
    sc bundle_exec rspec
    ```

    *The full test suite takes quite a long time to run. Take a look at the discussion questions while we're waiting for the tests to run*

1. Add a `rake ci` task.
    1. Copy [this `ci.rake` file](https://github.com/RepoCamp/duke2018/blob/ci_setup/lib/tasks/ci.rake) to the `lib/tasks` folder.

**Note:** You can see everything we just changed, compared to our base application, [here](https://github.com/RepoCamp/duke2018/compare/walkthrough...ci_setup). You can check out a version of our test application with a working test suite using  
 `git checkout ci_setup`.

## Run the test suite
### Option One: start servers as needed
*This is useful with continuous integration (CI) services like [TravisCI](https://travis-ci.org)*
1. Run the CI task. You should see a passing test suite:   
`rails ci`

### Option Two: keep test servers running in the background
*This is useful if you want to run single tests, or run tests often and don't want the overhead of starting Solr and Fedora each time*
1. In a new terminal session, start the test servers and keep them running:  
`rails hydra:test_server`
1. In your main terminal session, run your test suite  
`rails spec`
1. You can run a single test like this  
`rails spec SPEC=./spec/models/image_spec.rb:6`

## For discussion

* What is RSpec?
* Where are tests defined?
* Why does Knapsack have multiple spec directories? (`./spec` vs. `./hyrax-webapp/spec`) Which gets run by default?
* Compare the structure of our `./hyrax-webapp/spec` directory to our `./hyrax-webapp/app` directory. How are the similar or different?
* What does the output of our tests tell us?
    * What does "pending" mean in the context of our test suite?
    * What does that `Randomized with seed` line mean? What are we randomizing and why?
    * What is a DEPRECATION WARNING?
    * Why might we care about slow tests?
* CI stands for "continuous integration". What does that mean? How might we run this automatically?
