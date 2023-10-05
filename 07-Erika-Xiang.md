# **Week 03 - Random Generator**
- I love the beginner tutorials they are easy to catch up with. However, I felt the progress went a bit too fast last week since we started using SwiftUI. I am a bit afraid that I could not catch up.

- I learned arrays and randoms which are super helpful for this week's assignment (I got some basic knowledge on arrays and random since I learned some Python).

- For this week's assignment, I wrote a program that generates 10 random rectangles in different sizes and colors.
 1. I first created an empty array 'RectangleData' structs.
 2. I created 'ImageGeneratorView' as a custom view that displays the rectangles, which is 200 x 200 pixels.
 3. generateRandomImage() to generate random rectangles.
 4. Fun thing was that I added a button with 'action' to call the 'generateRandomImage' function. '.padding(), .background(), .foregroundColor(), and .cornerRadius()' modifiers customize the button's appearance.
 5. A binding property: @Binding is a property wrapper used to create a two-way binding between a parent view (ContentView) and a child view (ImageGeneratorView). It allows ImageGeneratorView to access and display the rectangles data from ContentView.
 6. I created a 'ForEach' loop to iterate over the rectangles array and create a view for each RectangleData element. The id parameter is set to \.self.id, ensuring that each rectangle is uniquely identifiable. 
 7. I created a 'RectangleData' Struct that represents the properties of each rectangle, such as its position, size, and color. It conforms to the 'Identifiable' and 'Hashable' protocols to make it suitable for use in 'ForEach'.
 8. Color.random() Extension provides a random() method to generate random colors. 

# **Week 04 - Audio and Timer**
I wanted to give my project a unique twist compared to John's demo. In my project, I incorporated tabItems to consolidate everything onto a single page while maintaining a multi-screen feel (or so I believe). While I understand how multiple pages function, I thought for my little kitten ASMR app, it would be more user-friendly to combine everything onto a single page. When users switch tabs, both the displayed image and audio change accordingly. Initially, I faced some confusion regarding the audio playback. Since users switch tabs, I needed to ensure that the audio and timer on each tab would stop and reset. At first, I struggled with this issue, but I eventually discovered that utilizing onAppear() and onChange() solved the problem. From that point on, my project progressed smoothly, and I gained valuable insights along the way!

Here is the helpful resource I found: [onChange() Modifier](https://www.hackingwithswift.com/quick-start/swiftui/how-to-run-some-code-when-state-changes-using-onchange)