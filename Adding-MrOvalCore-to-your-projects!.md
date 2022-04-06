# Adding MrOvalCore to your projects

## There are three ways to add MOC to your project.

### Way #1:

#### Download the Core.js file and put it in your project sketch

![image](https://user-images.githubusercontent.com/67367236/161290134-55ae95c6-e090-4d09-bfda-8af680e0219d.png)
![image](https://user-images.githubusercontent.com/67367236/161290019-7f93c272-b8b3-4d45-aeff-b9a7830dc126.png)

#### then in your HTML file add `<script src="Core.js"></script>` under `<script src="sketch.js"></script>`

### Way #2:

#### create a new file and name it anything and add it to your HTML like Way #1, and copy the code from the Core.js file.

### Way #3 (easiest):

#### add `<script src="https://cdn.jsdelivr.net/gh/MisterOval/MrOvalCore@master/Core.js"></script>` to your `<head>`

## Make sure to add `mOCSetup();` to your setup function, and `mOCContinue();` in your draw function