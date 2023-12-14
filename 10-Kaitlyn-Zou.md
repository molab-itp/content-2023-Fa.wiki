Excited to learn how to build mobile apps! My favorite mobile app is notes.

Homework Links

[Week 01 demo](https://github.com/zoukaitlyn/molab-2023/tree/main/Week01/MyPlayground.playground)

Days 1-7 of [Swift Fundamentals](https://www.hackingwithswift.com/100/swiftui). 

[Week 02](https://github.com/zoukaitlyn/molab-2023/tree/main/Week02/MyPlayground.playground/Pages)

Days 8-9 of [Swift Fundamentals](https://www.hackingwithswift.com/100/swiftui). Closures are confusing.

[Week 03](https://github.com/zoukaitlyn/molab-2023/tree/main/Week03/Week03Ramdomize)

This week I created a random shape generator. Clicking the button with randomize color, shape, and position.
--Confused about forced unwrapping optionals with '!'?

[Week 04](https://github.com/zoukaitlyn/molab-2023/tree/main/Week04)

This week I created a countdown timer. There are 2 options/tabs-- 5 seconds and 3 seconds. A sound will play when the timer runs out. 

[Week 05](https://github.com/zoukaitlyn/molab-2023/tree/main/Week05/Week05Timer5)

This week I incorporated a few of the class demos to my assignment from week 04. I switched to using audio downloads instead of URLs and had some trouble adding folders to Xcode. I ended up cloning and starting from the audio demo which seemed to fix the preview issue. I also added a custom font, storage, and experimented with a TextField element.

[Week 06](https://github.com/zoukaitlyn/molab-2023-kaitlyn/tree/main/Week06)

This week I mostly worked through the [Hacking with Swift tutorial series](https://www.hackingwithswift.com/quick-start/swiftui/swiftui-tutorial-building-a-complete-project). This series was super helpful in explaining @State, private, @EnvironmentalObject, @ObservableObject, and general SwiftUI elements and styling. I also tried creating a project with my own json file, however I had some issues getting Xcode to read the file. 

[Week 07](https://github.com/zoukaitlyn/molab-2023-kaitlyn/tree/main/Week07/Week07Data)

This week I continued my project from last week with reading json. I was able to pull data from a colors json file and display it in a navigation stack. I had a bit of issues using fill() with custom colors. I also experimented with image slideshows using this [demo code](https://github.com/Mahdimm/Image-Slider-SwiftUI)

[Week 08](https://github.com/zoukaitlyn/molab-2023-kaitlyn/tree/main/Week08/Week08Data)

This week I mostly focused on reading up on documentation and watching tutorials about color. I had a lot of trouble getting simple color picker sketches to work and color in general. I've been running into the error "type Color has no member" and cannot seem to figure out the argument. Many of the resources are a little outdated(using versions of Xcode before 14.3), so I'm thinking this may be part of the issue? I'm hoping to continue working through this and different color objects---UIColor, CGColor, Color, etc.

[Week 09](https://github.com/zoukaitlyn/molab-2023-kaitlyn/tree/main/Week09)

This week I continued working on my color app. I found and imported another color json file with color names + hex values. I fixed my issue from last week(redeclaration of the built in Color function) and was able to successfully pull all the json data into a list with navigation links. I also started thinking ahead in terms of features I want to add for my final. 

[Week 10](https://github.com/zoukaitlyn/molab-2023-kaitlyn/tree/main/Week09/ColorApp)

Final Project Proposal: Color Palette App

An app to keep track of your favorite colors + color palettes, get color recommendations, and learn about color origins and history!

Features: 

-Browse through different colors, learn about color origins, values, complements, etc.

-Create color palettes and save them to your personal library

-Insert a photo to extract a 5 color color palette

-Browse through randomly generated color palettes(allow user to customize size of palette?). Implement a swipe left or right functionality to save to your personal library

-Random color of the day: users will be able to learn all about a new color and its history every day

11/16: I got some super valuable feedback from June on some new features including:
1. Uploading a photo to extract a color palette
2. Using a camera to scan different objects for color information.

[Week 11](https://github.com/zoukaitlyn/molab-2023-kaitlyn/tree/main/Week09/ColorApp)

This week I continued developing my color app final project. I mainly worked on color details--users click on a color and will get information on color complement, shade palettes, tint palettes, etc. Given any RGB value, I implemented mathematical formulas and logic to calculate the information. My json color data is a mix of hex and rgb, so it was a challenge to convert between formats based on the formulas.

I also typed up a json file of colors + fun history facts. A new color at random will be displayed on the explore page every day. I took inspiration and quotes from Kassia St. Clair's ["Secret Lives of Color"](https://99percentinvisible.org/episode/the-secret-lives-of-color/). 

Next, I'm hoping to work on features that allow users to save a color to their personal library.
<img width="265" alt="Screenshot 2023-11-30 at 12 42 58 AM" src="https://github.com/molab-itp/content-2023-Fa/assets/121917589/aac5120c-ab42-4dff-8986-9a26c5adff6c">
<img width="287" alt="Screenshot 2023-11-30 at 12 42 30 AM" src="https://github.com/molab-itp/content-2023-Fa/assets/121917589/ab5765aa-2eea-4538-8c39-aedade713e17">

[Week 13](https://github.com/zoukaitlyn/molab-2023-kaitlyn/tree/main/Week09/ColorApp)

This week I implemented a feature to allow users to save a color to their personal library. Each color has a "Add to My Colors" button that saves the color on their profile. I used the iDine tutorial as reference.
<img width="269" alt="Screenshot 2023-12-06 at 11 19 08 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/121917589/4442e2ca-4820-498f-9ced-ee4f8afe87d2">
<img width="270" alt="Screenshot 2023-12-06 at 11 19 53 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/121917589/1b7e2de6-c3bf-42d6-b4d3-5eb1ae03554b">

[Final Project](https://github.com/zoukaitlyn/molab-2023-kaitlyn/tree/main/Week09/ColorApp)

**Project:** An app to keep track of your favorite colors, get color recommendations, and learn about color origins and history

**What works:**
1. All Colors Page: Displays a list of colors pulled in from a JSON file(includes color name + HEX value). When users click on a color, they are taken to a secondary page where color information is presented. This includes the RGB value, HEX value, color complement(computed mathematically), and shade and tint gradients(computed mathematically)


2. Basic Colors Page: Displays a list of basic colors pulled in from a JSON file(includes name, category, type, rgba, and hex information). When users click on a color, they are taken to a secondary page where the color information is presented, alongside shade and tint gradients. 
Users are also able to click the "Generate" button to display a random color fact along with its name, hex code, and a related fact. This information is stored in a predefined list. When the "Generate" button is clicked, a random element is chosen from the list and displayed. 


3. Profile Page: On each secondary color information page, there is an "Add to my Colors" button which sends the color to the profile page to save and display. Users are also able to customize basic profile information. Using the "Edit" button in the top right corner, users can modify their name and title.


**What does not work:**

-On basic colors page, I was unsure how to make the entire view scrollable. Currently, the color fact generator maintains a fixed position, covering half of the screen and basic color information

-On the user's profile, saved colors are displayed(name + color) but cannot be clicked into for more information


**Any plans for further work on project:**

-Add feature to create different palettes and save + group colors to select palettes

-Add color picker for users to create + save their custom colors

-Insert a photo to extract a 5 color color palette

-Browse through randomly generated color palettes. Implement a swipe left or right model to dismiss/save options.


**What you learned, major points:**

-Swift basics

-JSON: decoding a JSON file, using in views

-Sending information across views(environmentObject, observableObject)

-Styling/SwiftUI


<img width="271" alt="Screenshot 2023-12-14 at 12 23 14 AM" src="https://github.com/molab-itp/content-2023-Fa/assets/121917589/ceca5cfb-f0f2-4b8f-8643-ea4fed0cc84b">
<img width="268" alt="Screenshot 2023-12-14 at 12 23 34 AM" src="https://github.com/molab-itp/content-2023-Fa/assets/121917589/3c289a82-46dd-4fcf-89d1-21d01dba859b">
<img width="259" alt="Screenshot 2023-12-14 at 12 24 02 AM" src="https://github.com/molab-itp/content-2023-Fa/assets/121917589/0791e9e9-c2cb-4a0e-924e-71630ddb66c5">
<img width="261" alt="Screenshot 2023-12-14 at 12 24 26 AM" src="https://github.com/molab-itp/content-2023-Fa/assets/121917589/371710b8-e0da-48e9-a2b7-40a6525b228e">
<img width="266" alt="Screenshot 2023-12-14 at 12 26 05 AM" src="https://github.com/molab-itp/content-2023-Fa/assets/121917589/e675a62b-feaa-4678-b3a5-5e239fe1418d">
<img width="266" alt="Screenshot 2023-12-14 at 12 24 50 AM" src="https://github.com/molab-itp/content-2023-Fa/assets/121917589/575c416a-bac6-42d3-a199-f676317cf25e">







