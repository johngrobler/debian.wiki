Install Extrepo for manageing 3rd party repositories:<br>
`sudo apt install extrepo`

Enable contrib and non-free policies in Extrepo:<br>
`sudo nano /etc/extrepo/config.yaml`

Now enable Google Chrome via Extrepo:<br>
`sudo extrepo enable google_chrome`

Run apt update and then install Google Chrome Stable:<br>
`apt update`<br>
`apt install google-chrome-stable`<br>

Comment the duplicate repo entry if apt update errors:<br>
`sudo nano /etc/apt/sources.list.d/google-chrome.list`<br>
`apt update`<br>