Used for scraping images from google using the chromedriver.   

**Please read the** [requirements](https://github.com/danielwilczak101/EasyNN/wiki/Scraping-Google-Images#requirement) **for this to work. You will need to download your version of chromedriver for this to work.**

### Examples:
```Python
from EasyNN.utilities.scrape import scrape_google
scrape_google("dog")
```
Opens browser and downloads 5 images of dogs and puts the into images folder.
```Python
from EasyNN.utilities.scrape import scrape_google
scrape_google("dog", count=100)
```
Opens browser and downloads 100 images of dog.

```Python
from EasyNN.utilities.scrape import scrape_google
scrape_google("dog", target_path='./my_new_folder')
```
Opens browser and downloads 5 images of dog and put it into a folder named "my_new_folder".


### Requirement:
    chromedriver - 
        1. Install Google Chrome (skip if its already installed)
        2. Identify your Chrome version. In chrome go to  "About Google Chrome". I 
        currently have version 77.0.3865.90 (my main version is thus 77, the number
        before the first dot).
        
        https://chromedriver.chromium.org/downloads

        3. Download your corresponding ChromeDriver from the link provided for your main
        version and put the executable into the same folder as your python file.

### Function parameters:
    
**search_term:** The term you want to scrape google images for.  

**count:** Number of image to scrape from google.  

**driver_path:** Defaulted to the path where the python file is executed.  

**target_path:** Creates a directory with target_path name and puts all the images inside here.  

### Return:
Images folder with sub folder of the search term with images inside of there.