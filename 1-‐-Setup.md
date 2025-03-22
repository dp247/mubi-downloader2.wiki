Setting up mubi-downloader2 may be quite a pain, depending on your skill or comfort level. This wiki aims to make it as painless as possible, though there are certain things you'll have to acquire from elsewhere.

## Setting up your folders
1. To start with, download this repository, either with `git clone` or downloading as a zip and extracting. Your folder should look something like this:
```text
mubi-downloader2
├── mubi_downloader.py
├── README.md
└── requirements.txt
```
2. Install the requirements.txt file like so: `pip install -r requirements.txt`
3. In your favourite text editor, create a new file and save it as `.env` (that should be it's full name)
4. Open your new .env file, and add the following lines to it:
```text
authorization=
dt_custom_data=
language=
country=
output_folder=
```
Values should be filled in _without_ a space after the `=` sign, and no quotation marks 
| Key            | Details                                  | Where to find                                                                                                                                                                      |
|----------------|------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| authorization  | Bearer token used to authenticate a user | Open a movie on MUBI->Developer Tools->Network->Search for Viewing->Search for "bearer". You should paste the value including the word Bearer                                      |
| dt_custom_data | Header needed for getting a license      | Open a movie on MUBI->Developer Tools->Network->Search for CENC -> Search for "dt-custom-data". You don't have to supply the bit that says dt_custom_data - only the text after it |
| language       | Desired language for MUBI site and films | This should be a two-letter language code ([ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes)). Defaults to "en" if not provided.                                                                                           |
| country        | The region of your MUBI account          | You can find it in the MUBI URL. If left blank, defaults to your IP  address region                                                                                                |
| output_folder  | Where downloaded files should be saved   | Use one of the following options: `cwd` for the script's folder, `downloads` for your computer's Downloads folder; or specify a custom path                                            |

The .env file should now sit in the root of your folder like so:
```text
mubi-downloader2
├── .env
├── mubi_downloader.py
├── README.md
└── requirements.txt
```
