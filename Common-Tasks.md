## Starting & Stopping
1. ### Starting

    The first time you start the application, the system will initialize the required containers 
    from the images downloaded during the build process. This may take 3-5 minutes on a 
    relatively fast connection.  After the first run, stopping and starting the containers will be 
    significantly faster (typically under a minute).
    ```bash
    docker compose up web
    ```
    When you see `Listening on tcp://0.0.0.0:3000` in the logs, the application is ready.

    #### Congratulations!!!

   You can access the admin app in your browser at
   [https://admin-hyku.localhost.direct](https://admin-hyku.localhost.direct).
   > :thumbsup: You are now ready to start using Hyku! Please refer to **[Using Hyku](./using-hyku.md)**
   > for instructions on getting your first tenant set up.

1. ### Connecting to the web container

    From the root of your project directory (e.g. `./pitt2025`), You can start a shell terminal connection using
    ```bash
    sc sh
    ```

    From the root of your project directory (e.g. `./pitt2025`), You can start open the rails console using
    ```bash
    sc console
    ```
    Then, if you want to look at data for a specific tenant account inside the rails console, use
    ```
    switch!('tenant_name')
    ```
    (Replace _tenant_name_ with the name you used when creating the new account in the admin app.)


    You can run a specific command using
    ```
    sc exec COMMAND
    ```

    To see a full list of StackCar commands, use
    ```bash
    sc help
    ```

1. ### Stopping (stop)

    If you ran `sc up` in the foreground, you can use *Control + C* to stop the running 
    web container. If you're running in the background - e.g. `sc up -d`, you can stop the 
    containers using:
    ```bash
    sc stop
    ```
   
1. ### Stopping & releasing resources (down)

    Stop halts the runnining containers but does not tear down ephemeral resources used by Docker.
    If you want to release resources associated with your containers, for instance to rebuild from 
    a newer commit, you can use the "down" command:

    ```bash
    sc down
    ```

## Additional Docker Options

* ### Configuration

    Hyku configuration is primarily found in the `.env` file. Using the defaults checked out from
    GitHub will get you running out of the box. To customize your configuration later,
    see the [Configuration Guide](./configuration.md).

* ### Application name in URL

    Using StackCar, the APP_NAME environment variable defaults to your project directory name, 
    You can set this to another value in your local environment - e.g. 
    `export APP_NAME=sandbox` - or via the `.env` file. 
    The application path will be "https://admin-${APP_NAME}.localhost.direct" - e.g. 
    [https://admin-**sandbox**.localhost.direct](https://admin-sandbox.localhost.direct).

## Troubleshooting

* ### Docker Desktop

   You can use the Docker Desktop app to view logs, access container terminals and 
   view lost of other useful information about how your containers are running.

* ### Set up DNS and TLS certificates using StackCar

    If you install a new version of StackCar - ex. because you installed a new version of Ruby, you may need to re-install your local certificates

    Hyku makes heavy use of domain names to determine which tenant(s) to serve. On MacOS/Linux, 
    we recommended using [Stack Car](https://github.com/notch8/stack_car) to handle the necessary proxy setup including
    SSL certstificates.<br/><br/>

    During the certificate installation, you will be prompted for two passwords.
    The first is to unzip the wildcard certificate, you can find that password
    [here](https://github.com/Upinel/localhost.direct?tab=readme-ov-file#a-non-public-ca-certificate-if-you-have-admin-right-on-your-development-environment-you-can-use-the-following-10-years-long-pre-generated-self-signed-certificate).
    The second is your local system password to add the certificate to your local keychain.

    ```bash
    gem install stack_car
    sc proxy cert # Only need this once per stack_car version, requires passwords
    sc proxy up
    ```

*  ### Build the Docker images

    If you check out a new commit from HykuKnapsack or Hyku (in your `./hyrax-webapp` directory) you may need to rebuild your container images

    Downloading the base images your first time may take up to 10 minutes on a 100Mbit connection. 
    If you're on a slower connection, please be patient.

    ```bash
    docker compose build
    ```

* ### StackCar gives error: `service "web" is not running`

   Check that your are calling `sc` from the parent (pitt2025) directory, *-not-* from `hyrax-webapp`

* ### Browser displays "404 Page not found"** OR **"Bad gateway" error

   This can occur after your containers have started, and before the rails (web) application has
   finished initialization. Wait until you see this line in your terminal or log:
   ```
   web-1  | * Listening on http://0.0.0.0:3000
   ```

   You can also use the [Traefik](https://github.com/traefik/traefik) dashboard to see how local routing is configured http://traefik.localhost.direct/

   If the issue persists for more than a minute or two, and you see activity from containers
   in your terminal window, you may want to start over from scratch.

* ### Docker build / bundle install errors

   Errors including:
   > failed to solve: process "/bin/sh -c bundle install --jobs \"$(nproc)\"" did not complete successfully: exit code: 11

   > RUN bundle install --jobs "$(nproc)"

   > 4.242 Git error: command `git rev-parse --verify required_for_knapsack_instances` in

   Make sure you have a local copy of the `required_for_knapsack_instances` branch; this is required for 
   Knapsack installs to build succcessfullly.
   ```
   git branch required_for_knapsack_instances 5a7c54c
   ```
   Then re-run `sc build`

* ### UV Routing Error
   Attempting to view an item displays the error
   ```
   Routing Error
   No route matches [GET] "/uv/uv.html"
   Rails.root: /app/samvera/hyrax-webapp
   ```
   **FIX** `sc exec yarn install`



* **Nothing is working, I want to start over**
   - **Gentle**
     ```
     # type Control+C to stop your running containers
     sc up
     ```
   - **Firmer** 
     ```
     sc down
     sc up
     ```
   - **Sledgehammer**
     ```
     sc down
     docker system prune --all --force
     sc build
     sc up
     ```
   - **Nu-clear**
     ```
     sc down
     sc proxy down
     docker system prune --all --force --volumes
     docker volume rm $(docker volume ls -q --filter name=pitt2025)
     cd ..
     rm -rf pitt2025
     git clone --recurse https://github.com/RepoCamp/pitt2025.git
     cd pitt2025
     git remote add prime https://github.com/samvera-labs/hyku_knapsack
     git branch required_for_knapsack_instances 5a7c54c
     git checkout initial-stack-walkthrough # or the release, branch, or commit of your choice
     sc proxy up
     sc build
     sc up
     ```