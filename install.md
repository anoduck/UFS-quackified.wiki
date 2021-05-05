## Installing and Running the script during development

1. Perform a shallow clone of the repo, like a boss!

```bash
 git clone https://www.github.com/anoduck/UFS-Quackified.git
```

2. make sure that you have geckodriver installed and that it is `/usr/local/bin/geckodriver`. If not, you will have to open the script itself and modify this.

3. Install all the necessary requirements by opening photo-scraper.py and reading them from the top of the file. The requirements.txt file has been completely ignored during development.

4. Change Directory to the repo you just cloned and copy `input.txt.example` to `scraper/input.txt` and copy `credentials.yml.example` to `scraper/credentials.yml`. Then open up those files making desired changes.

```bash
cd to/the/repository/Ultimate-Facebook-Scraper
nvim input.txt
# make edits then
nvim credentials.yml
# Enter credential information
```

5. Currently the script is ran from IDLE3. If you do not have it, then acquire it. Open the script file within IDLE3 and press `f5` to run it.

6. Watch it scrape away for a few, then you might want to go do something more productive for a while.

7. If for some reason you discover that your profile has been blocked for using this script or a feature on the book of face has been disabled preventing you from successfully completing the scrape. Please submit a new issue to this repository so that we may make concessions and corrections to prevent this from further occurring again. 

8. Don't ever tell someone that you scraped their book of face profile, they will think this is really creepy, and no one wants to be a creeper.

