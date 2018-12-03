NEED: If you are using a custom .py file, with python dependencies that you can't !pip in (usually bc they are C-based libraries, like pandas).
Also, you change this .py file frequently, but don't wish to keep re-zipping the whole package, and/or having to update all your Lambda instances.
This also allows you to use the editor GUI rather than the S3 uploader -- allowing you direct access/easy editing of whatever parameters your function has. (Again, instead of having to edit the parameters in the zip file).
Negates the need for copies of zip package, each with different parameters (you can put in unique parameters into this file, directly in the editor, with all your Lambdas pointing at the same lib file -- which you can directly replace with updated copies).

SETUP:
(1) py file -- your custom library or function 
(2) zip package containing all Python libraries you need for your py file
       -> Note, use Sagemaker and import os, to !pip in whatever libraries you need, then zip, then download/export. This way, the same backend Linux version of the python libraries will work with Lambda (when I did this locally on MacOS or Windows, it didn't work). With this hack, you'll never have to change this zip package again (unless you need more libraries).
(3) this file, copy-and-pasted into the AWS Lambda editor (might need to set to Python 3.6).

Might not be necessary with new layers feature, but this is a hack that allows for you to import python zip package without using the AWS Lamda default GUI. It will import your dependent C-based libraries (unsupported in Lambda, eg. pandas, etc) in a zip package, and import your custom library separately (yourlibrary.py) from a S3 location. I found updating my custom library way easier this way because you don't have to rezip and reupload your zip package everytime, then re-point your lambda function to the new package. This way, you can simply replace your old lib file with a new one on S3, outside the zip package. This is useful with multiple Lambda functions running so that you don't have to manually update them all.