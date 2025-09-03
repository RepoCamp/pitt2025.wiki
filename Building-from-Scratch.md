This guide walks you through the steps to set up a [Hyku](https://github.com/samvera/hyku) application using [HykuKnapsack](https://github.com/samvera-labs/hyku_knapsack) which can be used with the other tutorials in this Wiki. We have followed the main outline of the [instructions in the HykuKnapsack README](https://github.com/samvera-labs/hyku_knapsack), but we've trimmed things down to the essentials to get a working environment up quickly.

## Goals:

* Set up a container based application using Docker
* Start Solr, Database, and Web containers
* Access the Hyku tenant admin application

### Prerequisites

* Recent version of Docker installed
* Recent version of Rails installed (< 3.4.0)
* Github command-line tools

## Steps

1. Starting in the directory you use for local development projects, run the following commands to fetch a 
   local copy of the HykuKnapsack project and name the upstream repository `prime`:
    ```shell
    git clone --recurse https://github.com/samvera-labs/hyku_knapsack my_knapsack
    cd my_knapsack
    git remote rename origin prime
    ``` 

1. Make sure we're using Hyku v6.2.0.rc1 for the tutorial
    ```
    cd hyrax-webapp 
    git checkout v6.2.0.rc1
    cd ..
    git add hyrax-webapp
    git commit -m "Use Hyku v6.2.0.rc1 as our base"
    ```

1. Create a new empty GitHub repository to track your unique changes, these instructions assume the repository is named `my_knapsack`. 
    - Visit https://github.com/new. 
    - Give the new repo a name and optional description, leave all the other options at their defaults. 
    - Click on the green `Create repository` button.
   
1. Follow the provided instructions under "**…or push an existing repository from the command line**". e.g.
    ```shell
    git remote add origin https://github.com/mark-dce/my_knapsack.git
    git branch -M main
    git push -u origin main
    ```

1. Create a local branch to track the "magic" upstream branch. We don't edit this branch; it exists to allow bundler to properly
   overlay local changes on top of the main Hyku application.
    ```shell
    git branch required_for_knapsack_instances prime/required_for_knapsack_instances
    git push origin required_for_knapsack_instances
    ```

1. Ensure you're running a recent version of Ruby.
   If you're running a version of Ruby older than 3.0.0, please install a more recent version > 3.0.0 and < 4.0.0.
    ```
    ruby --version
    ```

1. Install the StackCar gem to help manage your containers and create a private development network.
    ```
    gem install stack_car
    ```

1. StackCar lets you run secure HTTPS connections in your local development environment
   by configuring a locally trusted TLS certificate. During the certificate installation,
   you will be prompted for two passwords. The first is to unzip the wildcard certificate, 
   you can find that password [here](https://github.com/Upinel/localhost.direct?tab=readme-ov-file#a-non-public-ca-certificate-if-you-have-admin-right-on-your-development-environment-you-can-use-the-following-10-years-long-pre-generated-self-signed-certificate).
   The second is your local system password to grant permission to add the certificate to your local keychain.
    ```shell
    sc proxy cert
    sc proxy up
    ```
1. Start the Hyku containers.  
   The first time you start the application, docker will download required images and build containers for your services. 
   The fist-time process may take up to 10 minutes on a 100Mbps connection, possibly longer on a slower connection. 
   Starting and stopping after the first build takes under a minute.
    ```
    APP_NAME=hyku sc up
    ```

1. Wait for the web server to begin listening for connections. Watch for the following message in the container output: 
    ```shell
    web-1  | * Listening on http://0.0.0.0:3000
    ```

1. Open a browser window and go to the Hyku Tenant Admin homepage.
    * https://admin-hyku.localhost.direct

1. Create your first user account
    * Visit https://admin-hyku.localhost.direct/users/sign_up
    * Enter the display name, e-mail, and password you would like for your admin user in your local development environment
    * Click on the `Create account` button

1. Grand the new user super-admin privileges. Open a new terminal window, change to the `my_knapsack` project directory, 
   and run the following command:
    ```shell
    docker compose exec web rake "hyku:superadmin:grant[user@email.org]"
    ```

1. Refresh the Admin Homepage in your browser at https://admin-hyku.localhost.direct/. You should now see options to manage "Accounts" and "Users" in the top left navigation bar.

## Sample Code

To see the sample application at this stage, go to https://github.com/RepoCamp/pitt2028/tree/walkthrough