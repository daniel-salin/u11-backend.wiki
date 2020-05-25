Welcome to the u11-backend wiki!

Log entry: 25/05/2020
Decided to go with OpenCv and attempt facial/human recognition on the the camera script. This saves me from having to deal with redundant images that are just a waste of space. This will require a fair bit of work to get up and running on the raspi. The core idea here is to have the motion sensor always active on boot and when it detects motion it will take an image and see if it recognizes a "human figure". If not it will delete or just not save the image.

In addition I've managed to handle sockets via the ngrok and app on a local environment (where ngrok is hosting it online). Putting the video streaming on the back-burner before I've figured this out. 