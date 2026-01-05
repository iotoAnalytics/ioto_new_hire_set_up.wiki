![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/016293f9-37b2-4838-98c2-ed8d714a6665)

# Welcome

Welcome to **Onboarding - Part 2**! Things get a bit more complicated here. We'll break down what's required on you depending on your team.

Before continuing, verify that your device has **at least** 16GB of RAM. If your device has less than 16B of RAM, we will get you set up with a remote development environment.

# AWS Setup

All of our infrastructure is hosted on AWS. Some of our code bases depend on AWS services, which means we need to get you authenticated!

## AWS Console

Along with your email, you should have also received log in credentials for AWS. Like your email credentials, be sure to keep these in a secure location, and also reach out to us if you need your password reset.

To log in to AWS, visit the following link: [AWS Login - Goverlytics](https://d-926751ab89.awsapps.com/start#/)

Once there, fill in your IAM username and password, then hit **Sign In**.
![onboarding-aws-login](https://github.com/iotoAnalytics/goverlytics/assets/78891975/e0ed12e5-8299-4325-8f6e-933ca9bd6a9c)

![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/3352f274-5eab-4eb7-abac-54ccf1fc6b1b)

You'll be redirected to a page when you have an "AWS Account" icon, click on it and proceed to the "Management console"

![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/d2936d1e-7b73-47e5-a16b-2d6ca4494ae9)

This will take you to the **AWS Console**.

![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/12cd115b-c046-42d3-8ec1-82cb4eb055f4)

Before moving on to the other services, be sure to add a multi-factor-authenticator to your AWS account for security. First, navigate to the **IAM Identity Center (successor to AWS Single Sign-On)** service, _NOT_ the IAM service.

![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/39a03b40-342a-425e-a678-1af7e075d65d)

You'll see a link to **Users** on the left side of the page.

![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/58b0fa12-d99f-447a-b32e-03f30c73d250)

Then select your user from the list.

![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/a4aab713-0cb1-4bf0-8205-8914a7aa93e4)

After you've entered your IAM profile page, click on the the **MFA Devices** tab and click on "Register MFA Device".

![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/409a6e87-8ea4-4d23-b3f9-faf7b066e456)

Use any authentication application you like here. If you don't yet have an authentication application, we recommend [Authy](https://authy.com/). The mobile app is available for Android and iOS. More information can be found at: [How to enable 2FA for Twilio](https://authy.com/guides/twilio/).

## AWS CLI

You may occasionally need to work with AWS using the command line on your computer. To do this, you must install the AWS CLI and then configure your system with your AWS credentials. This also enables you to call AWS services from within your code on your machine.

Detailed instructions for installing the CLI for your respective operating system can be found at: [Installing or updating the latest version of the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html).

In order to start using your CLI, you need to generate a set of session tokens by authenticating your CLI client.

### Configuration
Firstly, we have to tell CLI where to go for authentication, run the following to start configuration:
```
aws configure sso --profile default
```

Fill the following fields:
1. **SSO session name**: ioto
2. **SSO start URL**: https://d-926751ab89.awsapps.com/start#/
3. **SSO region**: us-west-2
4. **SSO registration scope**: (Accept the default, hit Enter)
5. **Device Authorization**: (Your browser will open, enter your credentials, login, and hit allow on the next page)
6. **CLI default client Region**: us-west-2
7. **CLI default output format**: (You may choose the default, I personally use 'json')

Now your CLI is configured to log into our IAM Identity Centre, run the command in the next section to generate your tokens.

### Authentication
If your session tokens are missing or expired (after 12 hours of inactivity), you can regenerate your tokens using:
```
aws sso login
```
Your browser will open like in (5) from the previous section, login and hit allow.

### Compatibility Modifications
Unfortunately, boto3 does not support the config layout that `aws configure` generates, so we'll have to slightly modify the config file so that it is compatible with boto3.

1. Open the file `~/.aws/config/` (or `%USERPROFILE%/.aws/config` for Windows) in your favorite text editor, you should see something similar or exactly to this:
![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/dfbaf478-c8a2-460d-b974-06999045e058)
2. Copy the `sso_start_url` and `sso_region` lines from the `[sso-session ioto]` section to the `[default]` section. Your file should now look something like this:
![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/b053eb48-906f-416b-8e70-43e3540086ba)
3. Save and quit!

### Verifying your session tokens
Once set up you will now be able to access AWS resources through the command line. For example, run the following command:
```
aws s3 ls
```
You should see a list of the S3 buckets belonging to the Goverlytics AWS account. Nice!

This also allows you to access AWS resources locally in your code using **boto3**, which is the AWS Python SDK. Don't worry about getting this to run right now, but once you have it installed globally on your computer or in a virtual environment, you should be able to run the following Python code:

```
import boto3
s3 = boto3.client('s3')
response = s3.list_buckets()
print(response)
```

which will do the same thing as the CLI command above. Double nice!

# GitHub

You should have received an email to join our GitHub organisation. This would go to the primary email of your GitHub account, which is usually your personal email. Send your team lead a message on Teams when you have joined the GitHub organisation so that they can set you up with your resources.

## Notifications

You'll want to configure GitHub notifications for your work email so that your personal email doesn't get bombarded with work notifications. You will receive notifications throughout the day regarding GitHub issues & pull requests. It is a hard requirement to check your email **at least once every 4 hours** so that others are not blocked on their work waiting for your response. If you have a hard time remembering to check your email, set an alarm for 8AM, 12PM and 4PM to do so. Personally, I just leave my email client open in the background so that notifications come throughout the day, but this can be distracting when you need to get into a [flow state](https://levelup.gitconnected.com/understanding-the-programmers-flow-state-c6980c8bc430).

To configure GitHub notifications for your work email:

1. Go to [Settings &rarr; Email](https://github.com/settings/emails) and add your work email.
2. You will receive a confirmation email from GitHub on your work email. Click the confirmation link inside. It may take a few minutes to receive your confirmation email. Check out the [IOTO Theme Song](https://www.youtube.com/watch?v=dQw4w9WgXcQ) while you wait.
3. Go to [Settings &rarr; Notifications](https://github.com/settings/notifications) and click on **Custom Routing**.
4. Click **Add New Route**.
5. Select **iotoAnalytics** as the organization and your work email as the email.
6. Hit **Save**.

You probably want to leave your personal email as the primary email -- this means that your personal email will continue to receive notifications from elsewhere, whereas all notifications from work will be routed to your work email.

## SSH Key

1. Create a directory in your home directory called `repos`.
    ```
    $ cd ~
    $ mkdir repos
    ```
2. Create an SSH key using your work email with no password. When it prompts you for a file path or password, just press enter.
    ```
    $ ssh-keygen -t ed25519 -C <your-work-email>
    Generating public/private ed25519 key pair.
    Enter file in which to save the key (/home/<your-user>/.ssh/id_ed25519): 
    Enter passphrase (empty for no passphrase): 
    Enter same passphrase again: 
    Your identification has been saved in /home/<your-user>/.ssh/id_ed25519
    Your public key has been saved in /home/<your-user>/.ssh/id_ed25519.pub
    ```
3. Copy the contents of `~/.ssh/id_ed25519.pub`.
4. Go to [Add SSH Key](https://github.com/settings/ssh/new). Add a meaningful name to the key (mine is called `isaac-nixos-laptop` because this key is on my NixOS laptop). Select **Key type:** Authentication Key and paste the contents of your `~/.ssh/id_ed25519.pub` in the **Key** field. Then click **Add SSH key** at the bottom.

## Repositories

Our GitHub repositories can be found [here](https://github.com/orgs/iotoAnalytics/repositories). Here are the repositories you'll need based on your team:

- Data Science
    - [`data-analysis`](https://github.com/iotoAnalytics/data-analysis)
    - [`goverlytics`](https://github.com/iotoAnalytics/goverlytics)
<br/>
- Data Engineering
    - [`goverlytics`](https://github.com/iotoAnalytics/goverlytics)
    - [`goverlytics-scrapers`](https://github.com/iotoAnalytics/goverlytics-scrapers)
<br/>
- Development Operations
    - [`aws-serverless-developer-portal`](https://github.com/iotoAnalytics/aws-serverless-developer-portal)
    - [`client-api`](https://github.com/iotoAnalytics/client-api)
    - [`data-analysis`](https://github.com/iotoAnalytics/data-analysis)
    - [`goverlytics`](https://github.com/iotoAnalytics/goverlytics)
    - [`goverlytics-scrapers`](https://github.com/iotoAnalytics/goverlytics-scrapers)
    - [`web-app`](https://github.com/iotoAnalytics/web-app)
<br/>
- Full Stack
    - [`aws-serverless-developer-portal`](https://github.com/iotoAnalytics/aws-serverless-developer-portal)
    - [`client-api`](https://github.com/iotoAnalytics/client-api)
    - [`web-app`](https://github.com/iotoAnalytics/web-app)
    - [`goverlytics`](https://github.com/iotoAnalytics/goverlytics)

Clone each repository that you need.

1. Navigate to the repository page.
![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/426088aa-4f77-45a0-b8d2-9a0c6685295c)
2. Click on **Code**.
![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/536dc0d8-b9c8-42d0-84c6-a601835e4c2d)
3. Select **SSH** and copy the clone URL.
![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/881671ef-b53d-49ed-8841-326d15998d97)
4. In your terminal, navigate to your `repos` directory with `cd ~/repos`.
5. Clone each repository that you need with `git clone <repository-URL>`.

## IOTO Projects

The general workflow as a developer at IOTO is:

1. Find your team's [Project Board](https://github.com/orgs/iotoAnalytics/projects).
![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/c41c1f94-69f9-4237-a841-6e553e8f7b8d)
2. Drag an available issue in **Todo** to **In Progress**.
![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/be4957d4-0417-4e2e-871f-0e8e42235b6b)
3. Set yourself as the assignee.
![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/c2cc0f38-df1f-45e7-af91-0e3d3940371c)
4. If your issue requires a pull request:
    a. Go to your issue.
![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/28500dfe-7ab5-4e90-90c2-ced248545ffb)
    b. Create a branch from your issue.
![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/ffd6c5cb-18d4-43fa-a75b-f49d867fb485)
    c. Complete your work in your branch. Your work should meet the requirements outlined in the corresponding issue.
    d. Go to [Pull Requests](https://github.com/iotoAnalytics/goverlytics/pulls).
    e. Create your pull request.
![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/ab437927-aed3-43c2-8cfe-2fded261bc78)
    f. Set the source branch and compare branch, and then click **Create pull request**.
![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/703a503a-cf91-4daa-8307-5986d4dc6764)
    g. Add the following:
        - A title summarizing the pull request.
        - A useful comment outlining what the pull request solves, and anything that reviewers should know about e.g. implementation quirks, testing instructions. Add screenshots when possible.
        - **At least 2** reviewers, one of which is your team lead.
        - Yourself as an assignee.
        - Any relevant labels.

       Then click **Create pull request**. Do **not** add any projects or milestones to your pull requests.
    ![image.png](/.attachments/image-89a5840d-1a01-4862-ade2-77a41fed7206.png)
    h. Your pull request will be reviewed and potentially merged in the next code review. Do not merge your pull request before the next code review. Issues are closed after pull requests are merged.

    All communication for issues with pull requests should take place as follows:
    - Communication regarding requirements should take place in the issue.
    - Communication regarding implementation should take place in the pull request.

    You should clarify any requirements you're unsure about **before** you work on your pull request. Re-writing an entire pull request is much more expensive than a simple conversation.
5. If your issue does not require a pull request:
    a. Complete your work and then mention your team lead in a comment, outlining what you completed and providing links and screenshots when possible.
![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/6aa3debf-f173-456e-a8cc-82af8169c55b)

    If you are certain that your issue is resolved, close the issue.
6. Move your issue to **Done** when you are finished working one the issue, even if your pull request is pending review.
![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/915ccfa4-e064-482a-8d0f-fdd25ff2299d)
Keep in mind that issues can be re-opened if a reviewer believes the requirements are not met.

# Make

We use Make to manage our docker environments. To install Make, follow the instructions for your OS:

## macOS

1. Open Terminal.
2. Navigate to the desired directory.
3. Run `brew install make`
4. To verify the installation, run `make --version`

## Windows

1. Install the 'Individual' version of [chocolatey](https://chocolatey.org/install). Carefully follow the instructions on the website.
2. Open Windows Powershell with Admin privileges.
3. Run `choco install make`
4. To verify the installation, run `make --version`

If your Operating System is not included above, you probably know how to get make or already have it. If not, reach out to your team lead.

# Docker

We use Docker to manage consistent development environments.

## Installing Docker

Instructions can be found at [Get Docker](https://docs.docker.com/get-docker/).

## Development Environment Cheat Sheet

Here's a quick cheat sheet on how to use `docker` in our workflow. I recommend you take a screenshot.

- **Build Development Environment (Do This Once):** `make pbu_dev`
- **Start Development Environment:** `make load_dev`
- **Stop Development Environment:** `make save_dev`
- **Enter Development Environment:** `make connect_dev`
- **Exit Development Environment:** `exit`

You will want to save your development environment when not using it, otherwise it will consume resources and slow down your computer. On Windows, if you notice a process in your Task Manager called `vmmem` that consumes a large portion of your CPU, run `wsl --shutdown` in your powershell to kill it.

# Database Setup

Goverlytics data is stored in an [Amazon Neptune](https://aws.amazon.com/neptune/) graph database. We use [Neo4j](https://neo4j.com/) in development to query and manipulate data. Here's how to set up your local development database:

1. If you haven't already, clone the `goverlytics` repository.
2. Navigate to the `goverlytics` repository with `cd goverlytics`.
3. Start docker if it isn't already running.
4. Run `docker network create goverlytics`.
5. Run `docker volume create openparl-import`.
6. Navigate to the openparl directory with `cd openparl`
7. Launch your development database with `make pbu_neo4j`.
8. Download data from production with `make download_neo4j`.
9. Import data into the database with `make import_neo4j`.
10. Your data is now good to go! To explore goverlytics data, open up the Neo4j explorer by visiting http://localhost:7474/browser/ (bookmark this link). Select **No authentication** as the authentication type. You should now see something like this:
![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/b9d8341d-9331-4eae-8d7c-0c4c75397e97)

## Database Cheat Sheet

We have two development databases currently. Here's a quick cheat sheet on how to use each development database. I recommend you take a screenshot.

**Neo4j**
- **Start Database (first time):** 'make pbu_neo4j'
- **Start Database:** `make load_neo4j`
- **Stop Database:** `make save_neo4j`
- **Download New Data:** `make download_neo4j`
- **Import Data:** `make import_neo4j`

**JanusGraph**
- **Start Database:** `make pbu_janusgraph`
- **Start Notebook:** `make janusgraph_notebook`
- **Download New Data:** `make download_janusgraph`
- **Import Data:** `make import_janusgraph`

A few notes:
- You only need to download once when you first build your database, or when a new data dump is available.
- You will need to reload your browser session to continue querying data after an import.

## Cypher

Neo4j databases can be queried with the [Cypher](https://neo4j.com/docs/cypher-manual/current/introduction/cypher_overview/) language. Feel free to explore the database, create/delete nodes and relationships, and have fun! For reference on creating Cypher queries, see the [Neo4j Cypher Manual](https://neo4j.com/docs/cypher-manual/current/). Note that some advanced features of the language are incompatible with our production database, and therefore cannot be used in production code. If you're curious to see what works/doesn't work in production, check out the [openCypher Reference](https://s3.amazonaws.com/artifacts.opencypher.org/openCypher9.pdf).

Here's a starter query to get you going. Let's take a look at the current Vancouver City Councillors:
```
MATCH
(p:Person)-[:IS_INCUMBENT_OF]->
(g:Government)-[:GOVERNS]->
(m:Municipality {name: "Vancouver"})
RETURN *
```
![image](https://github.com/iotoAnalytics/goverlytics/assets/58916516/b58bd142-464b-4b95-89a9-6e4ea4fc4098)

# That's All, Folks

If you're not sure what to do next, check in with your team lead.