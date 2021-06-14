## Installing and Running the script during development

1. Perform a shallow clone of the repo, like a boss!

```bash
 git clone https://www.github.com/anoduck/UFS-Quackified.git
```

2. make sure that you have geckodriver installed and that it is `/usr/local/bin/geckodriver`. If not, you will have to open the script itself and modify this.

3. Install all the necessary requirements from the requirements.txt file.

```bash
sudo pip3 install -r requirements.txt
```
(If you discover there is a requirement not mentioned in the requirements.txt, please open an issue on github.)

4. Change Directory to the scraper folder inside of the repo you just cloned and copy `input.txt.example` to `scraper/input.txt` and copy `credentials.yml.example` to `scraper/credentials.yml`. Then open up those files making desired changes.

__Note on input.txt:__
What goes in this file is solely the username of a profile you would like to scrape, one username per line, of course. Do not include an url or the actual name of the profile, you will get an error that way. For example to scrape sleepy Joe "Not the Real President" Biden's profile, you would write `trump_won` or for Kamala "Not the Real Vice President" Harris's profile you would write `Kamala_is_afraid_of_the_border`. You get the drift...

```bash
cd path/to/cloned/repo/UFS-Quackified
cp input.txt.example scraper/input.txt
cp credentials.yml.example scraper/credentials.yml
cd scraper
nvim input.txt
# make edits then
nvim credentials.yml
# Enter credential information
```

5. Run the photo scraper.

```bash
python3 photo-scraper.py
```

6. Watch it scrape away for a few, then I suggest you move to another workspace and forget about it for the next 24 hours. 

7. If for some reason you discover that your profile has been blocked for using this script or a feature on the book of face has been disabled preventing you from successfully completing the scrape. Please submit a new issue to this repository so that we may make concessions and corrections to prevent this from further occurring again. 

8. Don't ever tell someone that you scraped their book of face profile, they will think this is really creepy, and no one wants to be a creeper.

