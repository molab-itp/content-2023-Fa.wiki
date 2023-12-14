Hi! 

One of my favorite apps is Top Stickers because I like making stickers to send to Clarissa :)

[Week 01](https://github.com/vliuv/molab-2023/tree/main/week01/MyPlayground.playground)<br>

I worked on completing days 1-7 of 100 Days of SwiftUI. For the assignment, I designed some Pac-Man ASCII art and recreated it in Xcode through functions and for loops.

[Week 02](https://github.com/vliuv/molab-2023/tree/main/week02/MyPlayground.playground)<br>

I worked on completing days 8-14 of 100 Days of SwiftUI. I created an image of the sunset emoji made out of small emojis and shapes. But as I kept adding to it, the code may have started to crash due to too many emojis being displayed from my for loops and ray function.

[Week 03](https://github.com/vliuv/molab-2023/tree/main/week03)<br>

I revisited the 100 Days of SwiftUI by doing some of the tests to practice concepts that I am still unsure about like closures and optionals. Then I created an app that randomizes a new aquarium each time the app is run, but I wasn't able to figure out how to create a button to refresh the page to generate a new aquarium.

[Week 04](https://github.com/vliuv/molab-2023/tree/main/week04)<br>

I had some technical difficulties with Xcode this week because it kept crashing and wouldn't play my audio files, especially in the preview mode so sometimes I had to use the simulator. I created an app where you can pick a location from the list and listen to an atmospheric audio of the place. I also have some questions on how to style pages with nav views and lists as well as the automatically generated back buttons.

[Week 05](https://github.com/vliuv/molab-2023/tree/main/week05)<br>

This week I decided to take the nav app we started in class and then change it to incorporate two of the demos listed. The first one I added was the Heart Shapes one, but I modified it and added some more shapes to create a blooming flower instead of a beating heart. Then I decided to deconstruct some of the Image Edit Demo and figure out how the code works by isolating it to only use the SF symbols, and then display multiple of the symbols in a grid instead of the overlapping images like the demo. I didn't run into many big issues with things not working, etc., but understanding all the moving parts of the Image Edit Demo was a challenge.

[Week 06](https://github.com/vliuv/molab-2023-victoria/tree/main/week06)

This week I ran into issues with trying to understand the JSON code to apply it to last week's homework. I ended up figuring out the Apple documentation and combined it with the chips demo to create a simple grocery list app first just to understand how to use the JSON code with some user inputs. I had trouble figuring out how to delete stuff so I went to office hours. Once I had the grocery list app completely working, I used what I learned and applied it to last week's demo which was a bit more complicated. But since I had learned some stuff by making a simpler JSON version first, it was much easier modify my week 5 app the second time around.

[Week 07](https://github.com/vliuv/molab-2023-victoria/tree/main/week07)

This week I took the insta filter demo and added a color average function to it to create an app that kind of analyzes and gradually breaks down the colors of an image. So the first level is just the regular image, then the second level is using the pixelate filter over the image, which you can change the intensity of with the slider from the demo. The last level takes the image and splits it vertically into 4 pieces and averages the color of each piece. This took a lot of trial and error to make sure I adjusted the function to get the correct area of the image to average instead of doing the whole image. I couldn't find good documentation that explained to me what all the parameters for the CIVector() meant so I had to do a lot of testing with images and just seeing if the average colors made sense.

[Week 08](https://github.com/vliuv/molab-2023-victoria/tree/main/week08)

This week I took what I made last week and built upon it to add a JSON storing function and image saving function. I wanted to see if there was a way to export the color averages and save them as an image, and I realized I could make a function utilizing the color averages to draw a UI Image and then save that instead of just using the color averages to color rectangles directly in the view. I also did some research on how to convert images into strings so that they could be stored in JSON and found extensions for UI Images and strings to convert between them. I then used that and what I learned about JSON in earlier weeks to convert the new image to a string, store that in the JSON then read the string and convert it back to an image to display the stored info in another tab on the app. 

[Week 09](https://github.com/vliuv/molab-2023-victoria/tree/main/week09)

This week I followed one of the Kodeco Firebase tutorials to make a multi-user grocery list. Implementing the code wasn't super challenging but it was sometimes a bit difficult to follow exactly what all of the code was doing at times. I ran into two issues though, one being when I followed the tutorial, I was told to use that specific bundle identifier but that didn't work when I ran the code. I needed to use my own unique bundle identifier and account, but the issue was that the actual Firebase app and Google info plist were set up with the Kodeco identifier. So I had to just add a new app with my bundle identifier to run it. The other issue has to do with the colors of the app, the top bar is supposed to automatically be green from the starter code, but I'm not sure why it isn't.

For my final project, I’m thinking of doing something very similar to what I worked on for weeks 7 and 8 with the photo color average app. I want to expand on breaking that color into a grid and then also look into using emojis for color representation and further abstraction. I also started doing some research this week and I want to learn how to save and display the images as files rather than strings in the JSON as mentioned in my feedback from class.

[Week 10]<br>
[Final Project](https://github.com/vliuv/molab-2023-victoria/tree/main/FinalProject)

For my final project I will be expanding on what I worked on in weeks 7 & 8. I am planning to make an app where you can pick a photo and the app will render a grid displaying the average colors of each square in the image (kind of like a pixelated version of the image), and then it will take that grid of average colors and convert them loosely into emojis and then return a grid of emojis representing that image. I’m thinking of exploring HSB color to convert the color values into emojis that somewhat represent the color hue at least. I also want the user to be able to save these images to their camera roll and/or upload them to a tab in the app that can store all of their previous uploads that they chose to save using JSON. The labels for the image will be stored as strings in the JSON, and I will look into saving, storing, and reading the processed images from files rather than converting them to strings in JSON. 

Feedback/comments: image processing is slow.

[Week 11]<br>
[Final Project](https://github.com/vliuv/molab-2023-victoria/tree/main/FinalProject)

This week I worked on converting the average colors to emojis to create the abstracted emoji image version of the uploaded image. I also added a loading screen for when the image is processing so it is clear that there is something happening in the app and that it didn't just crash/lag/stop working. My next step will be to refine some of the button actions and think about the user experience as well as update the UI and maybe do a simple animation or at least a static visual on the loading screen.

[Week 12]<br>
[Final Project](https://github.com/vliuv/molab-2023-victoria/tree/main/FinalProject)

This week I mainly worked on figuring out the UI design and doing some styling for my app. I've found that custom styling in Swift is often challenging since everything has the built-in style already, so I tried my best. I also added a clear image button so that that function can be separate from uploading because at one point I had it clear the image after you added it to your collection, but then I realized that someone might also want to download the image after so I separated those actions. I also started an about page which I will be working on finishing next. This page will explain how the image and color processing works and have an interactive color picker that demonstrates the emoji conversion. 

[Week 13/14 FINAL]<br>
[Final Project Repo](https://github.com/vliuv/molab-2023-victoria/tree/main/FinalProject)<br>
[Final Project Presentation](https://docs.google.com/presentation/d/1JzWyJjTxO0zepknAZ-h7kwJJzyyF3HMnjZ_JWlDPsa0/edit?usp=sharing)

This week I finished my app by working on the about page. The about page has the interactive color picker that changes the color of a rectangle. The app takes this input color and converts it to an emoji and displays that over the center of the rectangle. I also added a bit of writing explaining how the app works to process your image. 