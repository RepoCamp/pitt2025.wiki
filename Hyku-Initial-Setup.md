This guide walks you through the steps to get a docker-based development environment running locally. We've condensed the instructions for Hyku and HykuKnapsack to get you going quickly with a base development environment we can use to explore Hyku and experiment with new features.

## Goals:

* Start the Hyku admin application
* Create the first Administrator account
* Create the first Tenant site

### Prerequisites

* Rails 3.x installed on your local system
* Docker Desktop v4.x
* Git command line tools (e.g. `git clone`)

## 1. Get a local copy of the application
* ```
  git clone --recurse https://github.com/RepoCamp/pitt2025.git
  ```

## 2. Install gems
* ```
  bundle install
  ```

## 3. Set up a local development network and TLS certificate (so we can use HTTPS locally). 
During the `sc proxy config` setp, you'll be prompted for an unzip password - use `localhost`, then you'll be prompted for your local system password to add the certificate to your local keychain. 
* ```
  sc proxy config
  sc proxy up
  ```

## 4. Start up Hyku
* ```
  sc up
  ```
This will download docker images and create containers for all of your application components. The first time you run this can take up to 15 minutes on a 100Mbit connection. Please be patient, especially if you are on a slower connection. After the initial load, starting and stopping the application takes under a minute.

## 5. Open the Hyku admin application
Watch for the message `web-1  | * Listening on 0.0.0.0:300`. Once you see this message, you can access the admin app in your browser.
* Visit https://admin-hyku.localhost.direct/

## 6. Create a new super-admin user
Enter the e-mail and password for your new administrator when prompted
* ```
  sc exec rake hyku:superadmin:create
  ```

## 7. Log-in to the admin app
Use the e-mail and password you just supplied to login
* Click on the "Administrator login" link at the bottom of the Hyku homepage
  *-OR-*
  Visit https://admin-hyku.localhost.direct/users/sign_in

## 8. Create your first Hyku Tenant
A tenant is an isolated repository that can be managed and searched independently from other tenants running on the same Hyku host.
* Click on the "Accounts" link in the upper right navigation bar
* Click on the "Create new account" button
* Enter a name, like "sandbox" or "acme-library", for your new repository
* Click on the "Save" button to create your repository site

## 9. Enable Public access (i.e. disable local HTTP authentication)





