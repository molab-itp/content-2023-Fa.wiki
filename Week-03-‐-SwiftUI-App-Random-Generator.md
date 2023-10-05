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