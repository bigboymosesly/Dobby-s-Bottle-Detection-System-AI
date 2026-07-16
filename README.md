# Dobby-s-Bottle-Detection-System-AI
## Dobby AI


Dobby is an AI that uses a classification system to tell the difference between different kinds of bottles. There is around 5,000 images in each individual class 

Class 0: Beer_Bottles

Class 1: Plastic_Bottles

Class 2: Soda_Bottle

Class 3: Water_Bottle

Class 4: Wine_Bottle

### The Algorithm


The algorithm works by training the AI and telling it what kind of bottle was being displayed in the image. Inside of the bottle images it would feature different kinds of backgrounds so the AI could learn how to pick them out no matter what scenario they were in. This is so the AI doesn't confuse the bottles with anything else inside of the picture you tell it to classify

### How to Run This Project

Open the terminal and input the command 

"cd~jetson/inference" 

then, open the docker using ".docker/run.sh", after that, you drag the bottle image that you want identify and than from there you go to your donwloads folder and place it in any of the 5 classes subfolder of "test", afterwards input the command 

"imagenet.py --model=$NET/resnet18.onnx --input_blob=input_0 --output_blob=output_0 --labels=$DATASET/labels.txt $DATASET/test/(Class that you wish to identify said image with)/(Image of your choice).jpg $DATASET/test/output.jpg

,wait and then the finsiehd result should appear inside of your terminal. If you wish to see the physical image with the percentage of the class you choose to identify, go to the output file that you created in the data set under the classes.

### Video

video explanition: https://drive.google.com/file/d/1JALNmV20k5BxF12PwqGF7_vxfxKyXXmy/view?usp=sharing
