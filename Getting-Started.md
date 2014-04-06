## Basic Usage
NzbDrone will automate the task of searching for episodes from your favorite TV series posted to Usenet. The basic setup steps are as follows:

1. Add one or more Usenet Indexers
2. Connect to a download client
3. Add some TV Series that you want to be monitored

Once these steps are completed the workflow is:
1. NzbDrone will connect periodically to your Usenet Indexers and download their RSS feed that lists the latest usenet uploads.
2. If any upload on this list matches an episode that you have monitored, it will download the NZB file for that release.
3. NzbDrone will then send the NZB file to your download client.
4. The download client should move the completed download to your Drone Factory Folder.
5. When NzbDrone detects a new file in the Factory Folder, it will look at the file's name to determine what show and episode it is, rename it a standardized filename, and move it to your show's root folder.


## Adding an Indexer
