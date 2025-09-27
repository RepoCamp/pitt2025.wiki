## Goals

  * Set up the application for RSpec
  * Run the local test suite

## Lesson Setup

If you are completing the lessons in order during the workshop, your system should be all ready.  If you're completing this lesson on it's own, please complete the same [Lesson Setup](https://github.com/RepoCamp/pitt2025/wiki/Hyku-Stack-Walkthrough#lesson-setup) as the previous lesson.

## Set up RSpec

In this workshop, we're going to follow the practices recommended by [Test Driven Development](https://en.wikipedia.org/wiki/Test-driven_development). That means we're going to be writing automated tests for each new feature we develop. In order to do that, we first need to set up an automated test suite.

The Samvera community tends uses [RSpec](http://rspec.info/) for testing rails applications. Hyku & HykuKnapsack come with RSpec already configured and a complete test suite ready-to-run. We'll run the exisiting tests first. Later we can add our own new tests for new features we develop.

## Run the test suite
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
