## Installing and Running the script

1) Perform a shallow clone of the repo, like a boss!

```bash
 git clone --depth=1 https://www.github.com/anoduck/Ultimate-Facebook-Scraper
```

2) Download the chromedriver that is compatible with the version of chrome that your are using and place it in your home directory under bin.  

_To find out which version is compatible reference: https://chromedriver.chromium.org/downloads_

```bash
cd $HOME/bin
wget https://chromedriver.storage.googleapis.com/$CHANGE_TO_DESIRED_COMPATIBLE_VERSION_NUMBER/chromedriver_linux64.zip
unzip chromedriver_linux64.zip
```

3) Install all the necessary requirements plus the additional ratelimit module with pip

```bash
sudo pip3 install -r requirements.txt
sudo pip3 install ratelimit
```

4) Change Directory to the repo you just cloned and copy `input.txt.example` to `scraper/input.txt` and copy `credentials.yml.example` to `scraper/credentials.yml`. Then open up those files making desired changes.

```bash
cd to/the/repository/Ultimate-Facebook-Scraper
nvim input.txt
# make edits then
nvim credentials.yml
# Enter credential information
```

5) You are ready to scrape, so strap on your seatbelt and launch the script.

```bash
python3 scraper.py
```

6) Watch it scrape away for a few, then you might want to go to a movie or something.

7) If for some reason you discover that your profile has been blocked for using this script or a feature on facebook has been disabled preventing you from successfully completing the scrape. Please submit a new issue to this repository so that we may make concessions and corrections to prevent this from further occurring again. 

