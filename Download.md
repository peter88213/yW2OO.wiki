## Link
[Download yW2OO v1.0.0](https://github.com/peter88213/yW2OO/releases/download/v1.0.0/yW2OOv1.0.0.exe)

## What you get

The yW2OO Software comes as a self-extracting zipfile containing:
* `README.txt`: Short description of the software package (English language).
* `LIESMICH.txt`: Short description of the software package (German language).
* `Install.bat`: Installation file to put everything at the right place.
* `yW2OO.py`: A script to be executed automatically before opening the HTML file in OpenOffice Writer.
* `yW2OO.oxt`: OpenOffice extension containing a required macro library.
* `Manuscript.ott`: Document template for optional use.
* `LICENSE.txt`: Terms and conditions.


## Installation

1. Run the self-extracting zipfile `yW2OOv1.0.0.exe` (double click) and choose a folder within your user profile (e.g. `My documents`). A folder `yW2OO_Installation_files` will automatically be created for all content.

2. Move into the `yW2OO_Installation_files` folder and run `Install.bat` (double click). This will copy all needed files to the right place and start Office's Extension Manager. Confirm the installation of the extension `yW2OO.oxt` and close the Extension Manager window.

3. Now you should see a newly generated file `writer.bat`. Copy this file into the `Export` subfolder of your yWriter project (_Do not move!_ -- you might need a copy for every yWriter project).


## Usage

1. Write your novel in yWriter5. Use Italics as you wish for emphasis, inner thoughts, dreams, memories, foreign words and titles (except song titles which must be placed inside quotation marks). Use Bold as you wish for loud cries, Newspaper or poster headlines, acronyms and so on. Use "--" for dashes. space them, if you want European style em-dashes; otherwise you will get US style en-dashes.

2. Let yWriter export your project to `<your project folder>\Export\Exported Project.html`.

3. You may close the web browser window showing `Exported Project.html`. Exit yWriter.

4. Move into the `<your project folder>\Export` folder.

5. Run `writer.bat` (double click).

6. If everything goes well, OpenOffice Writer will start automatically and show your document as a OpenDocument file named `Exported Project.odt` with a hierarchical structure and with the right styles applied.

7. Apply a template (recommended: `Manuscript.ott`). If you are unfamiliar with this, Use the help function or see the [OpenOffice Wiki Page](https://wiki.openoffice.org/wiki/Loading_styles_from_a_template_or_document).

8. Set the correct document language.

9. Have fun editing your nice and neat document.


