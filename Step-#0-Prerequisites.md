# Prerequisites
Before you can do much with this project you'll need to download and install the Google Cloud SDK that enables you to work against GCP. You also need an account that gives you access to GCP and allows you to create projects.

# Install Google Cloud SDK
Installing the SDK is best done by following Googles own [quick start](https://cloud.google.com/sdk/docs/quickstarts) for that.

# Google Cloud account with billing or free trial
Billing is basically creating a resource that contains you credit card number and then connecting it to things that cost money. So that can be dangerous, unless it's someone else's credit card of course!

If you work at a company that already uses GCP they probably have a billing configured that enables you to create projects that they pay for. You'll need to communicate!

If you don't work at such a company or you just don't have the energy to communicate, own a Gmail-address and haven't yet used it at GCP then you can get a free trial. Just go to [GCP](https://cloud.google.com/) and click to get started for free. You'll get enough free credits to try all the things in this showcase and more.

# Step #1
The first step is to clone the code of this repository using git. You need to do that because the source contains a build file that you will run locally, and the output of that build forms the very basis of every other step in this showcase.

Pick a nice spot in your file system and clone the repo either using some IDE like IntelliJ or Eclipse alternatively by using git on the command line:

`git clone git@github.com:grzzboot/pingpong-service.git`