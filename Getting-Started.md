### Basic Usage

NzbDrone will automate the task of searching for episodes from your favorite TV series posted to Usenet. The basic setup steps are as follows:

1. Add one or more Usenet Indexers
2. Configure your Drone Factory folder
3. Connect to a download client
4. Add some TV Series that you want to be monitored

Once these steps are completed the workflow is:

1. NzbDrone will connect periodically to your Usenet Indexers and download their RSS feed that lists the latest usenet uploads.
2. If any upload on this list matches an episode that you have monitored, it will download the NZB file for that release.
3. NzbDrone will then send the NZB file to your download client.
4. The download client should move the completed download to your Drone Factory folder.
5. When NzbDrone detects a new file in the Drone Factory folder, it will look at the file's name to determine what show and episode it is, rename it to a standardized filename, and move it to your show's root folder.


### Adding an Indexer
_(Settings -> Indexer)_

NzbDrone comes pre-configured for one free indexing services, Wombles. It is recommended that you add at least one other indexer, which will require you to sign up with one and receive an API key. This is required to perform manual searches for wanted episodes.

### Configure the Drone Factory folder
_(Settings -> Download Client -> Options)_

The Drone Factory is the folder that your download client will move completed downloads into. NzbDrone will monitor this folder regularly for the presence of new files. This folder should be different than your regular completed downloads folder, and should only be used for files that should be processed by NzbDrone.

### Connect to a Download Client
_(Settings -> Download Client)_

One download client is required, which NzbDrone will send NZB files to. The most popular is [SabNzbd](http://sabnzbd.org/).

To connect to an installed instance of Sabnzbd:

1. Click the icon to add a new download client
2. Select Sabnzbd
3. Configure the various settings shown:

> * **Name** - Can be anything
> * **Host** - Host computer running Sabnzbd. _default: localhost_
> * **Port** - Port of Sabnzbd installation. _default: 8080_
> * **API Key** - Port of Sabnzbd installation. _default: 8080_
> * **Username** - Sabnzbd login name, if set. _default: none_
> * **Username** - Sabnzbd password, if set. _default: none_
> * **Category** - Optional category that the download will have within Sabnzbd. Category is usually used to have Sabnzbd move downloads to the Drone Factory.
> * **Recent Priority** - Download priority for episodes that aired within the last 14 days.
> * **Older Priority** - Download priority for episodes that aired more than 14 days ago.
> * **Use SSL** - Connect to Sabnzbd via HTTPS, if configured. _default: no_
