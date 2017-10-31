After we have NPM setup on our machine, we can begin our project by following [AWS's nodejs setup guide](https://aws.amazon.com/sdk-for-node-js/).

Luckily, we won't have to do any library setup, because this project already has that all setup for us. Instead, after we `git clone` this project to our machine, we simply need to setup our AWS credentials on our machine.

To add the credentials file, the standard procedure is explained in the "Configure" section of the above *AWS nodejs setup guide*. Basically we need to create a `credentials` file to store our credentials. We create our credentials in AWS by following the [Getting Your Credentials](http://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/getting-your-credentials.html) guide.

When we create our users through this guide, we want to make sure that we give our user "ReadOnlyAccess". This will allow the program to read the data from AWS that we need.

After setting up our credentials on our local machines, we should be able to simply run our project without any other configuration.