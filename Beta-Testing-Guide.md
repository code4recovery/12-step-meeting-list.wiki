# Introduction

Beta (or Release Candidate) testing is the final stage of preparing a software product prior to release as a stable version. A goal of beta is to catch any remaining bugs by using the software in real-world applications and with acutal (or copies of) data.

Beta software is not considered ready for prime time, and it certain cases could result in loss of data. It is imperative that anyone using pre-release (**beta** or **rc**) versions of Code for Recovery products back up their production data prior to installation of the software.

# Approach
A common strategy testers should consider is to first install the software on a staging or test site rather than the productions site your users are relying upon. Using a *copy* of your live data, start by using the software as you normally would. If no problems are encountered, and only after backing up your live site data, consider installing the software on your public site. Again, only do this if you're comfortable the software is working as expected, and only after you've made a good backup of your data and site.

# Reporting Problems
If you encounter problems (errors, unexpected behavior) during use/testing, please submit a bug report using the software's issues page on GitHub. Fill out the bug report completely, making sure to note that you're testing the **release candidate/beta** version. The more information you can provide, the quicker we can identify and correct the issue.

# Installation
Installing pre-release Code for Recovery software generally requires root/admin access to your server or hosting site. Most often this is accomplished through shell (`ssh`) or `FTP` access. With Wordpress plugins (i.e., for `12-step-meeting-list`), you may be able to use the plugin updload features as long as you have permission to write to the plugins folder `[path to your wordpress installation]/wordpress/wp-content-plugins`.

# Steps To Obtain Pre-release Software

Code for Recovery development software is available at our [GitHub account](https://github.com/code4recovery). Although we have a number of repositories in our account, only a handful contain actively-developed software for end-user use. The Wordpress plugin [12-Step-Meeting-List](https://github.com/code4recovery/12-step-meeting-list) currently needs the most help with beta testing, but other meeting management apps like [Wagtail Meeting Guide](https://github.com/code4recovery/wagtail-meeting-guide) are available for use and testing as an alternative to Wordpress.

# Example
Example steps to install `12-step-meeting-list` for testing:

1. If not provided via email, download the **rc** version from the [`develop` branch](https://github.com/code4recovery/12-step-meeting-list/tree/develop) of TSML. Easiest is to select the `.zip` file. Click on "Code" and select "Download ZIP":

    [[https://github.com/code4recovery/12-step-meeting-list/blob/main/images/download_zip.jpg]]
![Download](images/download_zip.png)

1. Deactivate the `12-step-meeting-list` plugin through website admin console.

1. Backup your data and website, maybe even two or three times.

1. Click **"Add New"**

1. Click **"Upload Plugin"** and follow instructions on the screen. If you get the error below, you may have to increase the allowable size of uploads for your server. [This site](https://kinsta.com/knowledgebase/the-uploaded-file-exceeds-the-upload_max_filesize-directive-in-php-ini/) is one example of instructions regarding how to do this. 

    ![Upload Maximum Size Exceeded Error](https://github.com/code4recovery/12-step-meeting-list/blob/main/images/upload_max_error.png)

1. Activate the `12-step-meeting-list` plugin. You will then be returned to a page similar the image below:

    ![Sample Plugin Page](https://github.com/code4recovery/12-step-meeting-list/blob/master/images/sample_plugin_page.png)

    Note that two versions of the plugin are installed, but that the new one will show the proposed version and, in most cases, **rc** or **b** (for beta).

1. Begin testing.

1. If you decide or need to return to the official released version, deactivate the **rc**/**beta** version, ***but do not click "delete". Doing so will delete you meeting data.*** Instead, you will need to delete the folder containing the test plugin (typically, `12-step-meeting-list-develop`).

Once installed, you should be able to use existing data for your testing, or add new data as you normally would.

Thank you for helping to make sure our community's software works!

[[images/codeforrecovery_logo_circle.png]]