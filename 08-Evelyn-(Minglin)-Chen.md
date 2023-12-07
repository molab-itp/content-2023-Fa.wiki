### Final Project Idea

My final project idea will be to make an online food order application for the brand "CHILI CHILL" in which I designed their logo and the entire brand visual identity. and i will use my prototype and wireframe to develop this App.
https://www.figma.com/file/fSC5ngukxD8O4epXwisYf0/Chillll?type=design&node-id=28-64&mode=design&t=uDmtRlGycuHEKnVo-0


Functions:




week1 to week2 

I spent my time following Swift for 100 days to practice my syntax and some fundamental knowledge for my Swift coding skills. 
https://www.hackingwithswift.com/review/sixty/for-loops
this test is very useful to memory syntax 
<img width="606" alt="Screenshot 2023-10-26 at 10 03 51 AM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/4d985e1a-bd32-4269-9be0-3d60be9102f8">

![doc2 copy](https://github.com/molab-itp/content-2023-Fa/assets/93282772/46e22a3e-67eb-4b10-bc84-9b5ab95e68f5)
![docu1](https://github.com/molab-itp/content-2023-Fa/assets/93282772/3c3cb678-6fcd-4071-a8ac-3e1db5544925)
Week3
<img width="293" alt="Screenshot 2023-10-26 at 10 04 48 AM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/a32efe59-16bd-47b0-87d5-48355818ffe5">
Still continued to study Swift's fundamental knowledge and learn the Closure 

Wee4
Followed the Swift Ui 100days learned the picker for loop function and blended it into my 
<img width="1375" alt="Screenshot 2023-10-26 at 10 06 17 AM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/d7a044ff-9a01-4493-85b1-446a975aa883">
and learned how to add icons and images and customize the layout.


WEEK5
This week, learned how to add an audio function and made a music player. I used Figma to do some UI design first and followed YouTube to develop this audio App. Also, practiced more navigation link issues which I had last week. Last week, when I tried to create a navigation view and link, I found it could not navigate the destination to which I really wanted to navigate.  
Soon, I found out that this function overlapped with the button function so I removed the function and still kept those styles. Problem solved.
Another problem that I discovered is that when I used the navigation link, the IOS(Apple) will automatically create a back button at the top of the canvas. So, to solve this problem
and learned to add this line of code.navigationBarBackButtonHidden(true) /*to hide go back button*/
So, can remove the < back button which the navigation view automatically created on the page, and make the entire user interface more concise.
Also, this week met a problem because I manually updated code in Github so it caused my entire repository messed up and caused too many conflicts and I removed and created an entirely new repository.
![cover](https://github.com/molab-itp/content-2023-Fa/assets/93282772/80701d2c-c39b-489a-998a-39ec87878888)

<img width="1409" alt="Screenshot 2023-10-26 at 10 13 22 AM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/e1bcec3f-63ea-485d-8ceb-d60b5e4ed08a">



WEEK6

This week, I learned ViewController and made a  guess flag game also learned how to customize my fonts into the Xcode.
I coded out the functional frame first and used Figma to adjust the UI.
<img width="1403" alt="Screenshot 2023-10-26 at 11 10 36 AM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/cac4a46c-9058-4332-aa0b-d8e80e59f35f">



<img width="1408" alt="Screenshot 2023-10-26 at 11 10 59 AM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/8ccb6387-d8fb-4f36-b9b3-5fb52985b12c">

WEEK 7 and WEEK 8 (October 28) 
Continued working on my CHILI CHILL project and added a navigation tab menu on the home page, coded out the frame, and added some pictures based on my Figma. Learned how to add icons by SF Symbols
<img width="1230" alt="Screenshot 2023-10-27 at 10 42 09 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/dc799abc-6bbc-4e33-830e-bbcca28b8814">
I used for loop  function to loop the images and text 
let imageNames = ["image1", "image2", "image3"]
    let silider2 = ["Overloaded  Beef Burger", "6thSense  Chicken Nuggets", "nothing special  chicken wings"]


**and I have also learned the difference between ZStack, VStack, and Hstack.**
ZStack.A ZStack is a container view in SwiftUI that allows you to overlay multiple views on top of each other along the z-axis. In other words, it's used to create a stack of views, with each view appearing on top of the previous one, much like arranging elements in layers. This can be useful for creating complex layouts or overlays in your SwiftUI application.
 

After I added the Horizontal carousel, I learned VStack is for vertical view and it is a default in Swift, and HStack is for Horizontal carousel. and if i wanted to remove the control bar i needed to add 
**showsIndicators: false)** after the ScrollView code

so the completed code is 
**crollView(.horizontal, showsIndicators: false) {**

and i want to create a navigation view and navigation link for my for loop function " let imageNames = ["image1", "image2", "image3"]"
so I need to add a line of code
 NavigationLink(destination: destinationForImage(at: index)) {
inside of ScrollView and also make another function inside of the body this significant code is for the for loop function (images) and make sure when I click the function it can navigate me in the right direction.
case 0, case 1, case 2 represent and indicates with** [imageNames array]**
and the return will go to the right destination. 

    func destinationForImage(at index: Int) -> some View {
        switch index {
        case 0:
            return burgerdetails()
        case 1:
            return destination()
        case 2:
            return destination2()
        default:
            return AnyView(EmptyView())
        }
    }
}


And I linked these pages together, 
so the user flow will be** login page -> start your chill -> homepage -> image card -> detail page** 
<img width="1240" alt="Screenshot 2023-10-28 at 12 04 20 AM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/d55bd471-b8f1-4343-8311-d7f06a7cccf4">

![Screen Recording 2023-10-28 at 12 17 47 AM (1)](https://github.com/molab-itp/content-2023-Fa/assets/93282772/547d1230-0e1f-420e-9a44-bdae65e4adbe)

and also i use another for loop for my "SNACKS" section, so i don't need to manually add these image and text 
ScrollView(.horizontal, showsIndicators: false) {
                    HStack(spacing: 10) {
                        ForEach(0..<silider2.count) { index in
                            VStack {
                                Image(silider2[index])
                                    .resizable()
                                    .frame(width: 130, height: 130)
                                
                                Text(silider2[index])
                                    .frame(width: 150)
                                    .fixedSize(horizontal: false, vertical: true)
                            }
                        }
                    }
                }
                .padding(.top, -25)
                .padding(20)

**Here,**
 Text(silider2[index]) /*it can display the text based on the image's name. So, I only need to add the correct image's name. The Swift can loop these names for me. and I added this code
  .fixedSize(horizontal: false, vertical: true)
because I made these texts too long, so I wanted to separate them into two lines.
so, the vertical true will separate this text into two lines. The Syntax is so different than JS, and I can adjust the text font size in order to make sure the UI design is visually appealing 

                                    .frame(width: 150)
                                    .fixedSize(horizontal: false, vertical: true)

<img width="1209" alt="Screenshot 2023-10-28 at 12 32 18 AM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/5fcb1686-e308-44a3-92e6-008d12c56355">


Nov.1
Updated the item details page.
**There are some problems that need to be solved in the future.**
1. Don't know how to change from's default background color, so it still is grey. Tried to add 
 .background(Color.white) . at the end of the Form section But it failed. 
2. I don't know how to link the destination in each Tagbar in the navigation bar. Tried to set an individual function at the end of the body code and make it return but failed.
3. trying to figure out how to blend the JSON data into Menu page 

4. need add a new banner in the home page and link it into my random function page (for fun)

<img width="1161" alt="Screenshot 2023-11-01 at 11 38 05 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/e372bf5d-0be2-4272-9052-f9d3a3e96b68">

Nov 15, Week9- week 10 Updated

Added and modified the JSON database for my menu page.


<img width="882" alt="Screenshot 2023-11-15 at 9 32 11 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/dac6d2a8-d093-4ea7-a803-3c6f6eac7872"> 
and set different strings in each category in the for loop function. Added icons and thumbnails for each item.
For adding the icons to the Menu page, I added a   code of 
[private func imageForRestriction(_ restriction: String) -> Image { function.]

<img width="636" alt="Screenshot 2023-11-15 at 9 56 15 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/abb50a01-4fb1-4a9c-aa92-8d16094ce7b3">.So according to the Json data, so, it can separated into different case, each case indicate different value of different items and return in correctly Image's name.
<img width="353" alt="Screenshot 2023-11-15 at 9 34 58 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/6185a860-1ab4-4305-a788-6706b6a85272">

To fix the navigation bar and navigation problem, I used the tabview function to create a  new main view and link each page.

New Problems need to be fixed. Every time when I add OrderView into MainView, it always crashed


<img width="963" alt="Screenshot 2023-11-15 at 9 42 57 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/60af49e7-d6c5-470f-87fb-88c6e2d3b9a6">

ALso, i added a new banner for the random food function.

<img width="416" alt="Screenshot 2023-11-15 at 10 04 49 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/d15731be-745c-42ad-8b7e-00e3342c45c8">


![Screen Recording 2023-11-15 at 10 11 10 PM (2)](https://github.com/molab-itp/content-2023-Fa/assets/93282772/9a33ebc2-3606-4c3e-a8ff-0fecda3c7b06)

week11 -week12 updated

To solve the problem of crashing, I noticed there was a lack of a .environmentObject(Order()) in the struct.
So, I added it to my main view page and some certain pages that i need to interact with.
<img width="492" alt="Screenshot 2023-11-23 at 8 42 06 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/f2ed973f-4c6f-40c6-b969-ed5b704b91b2">
SO, now the order function works well.

<img width="1138" alt="Screenshot 2023-11-23 at 8 43 49 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/916c4aac-5e87-4805-b2b7-a8167f6379a1">

In last week, after i added json data into my menu list, i noticed i can't collaborated these data and connect into my order function.
So, i used the exsiting json data and redesign the home page in for loop function and added two new strings for these two different section.
I re-design these sections from a vertical way to a horizontal way, and write two individual functions  Itemforhome(item: item) and ForEach(menu[1].items) { item in
                                    NavigationLink(value: item) {
                                        Item2forhome(item: item) my section bars.
And also used navigation link let these functions navigate into itemdetail page base on the json page.
So, the jaso data would crossing entire App function and when user place the order it can go to order page to caculate the total price and giving the tip.
      
<img width="653" alt="Screenshot 2023-11-23 at 8 46 32 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/eb8fcee7-2125-439b-ae43-165efa6c9d2e">
<img width="367" alt="Screenshot 2023-11-23 at 8 52 39 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/22f09450-30ba-40b5-903e-05de4025310a">
<img width="320" alt="Screenshot 2023-11-23 at 8 52 42 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/451e0f25-c8d4-473b-b260-f7664af25c6c">

<img width="389" alt="Screenshot 2023-11-23 at 8 52 47 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/ee5ed81f-2b66-4e74-a035-f20c1b8a479b">
<img width="329" alt="Screenshot 2023-11-23 at 8 52 52 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/aa516d4f-fe3a-4d24-a6fa-ae3840b59298">

<img width="402" alt="Screenshot 2023-11-23 at 8 52 59 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/98beaa73-73

Nov, 29
Tried to integrated the json into random function page but always error   
<img width="645" alt="Screenshot 2023-11-29 at 10 45 22 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/be2f50db-2751-46d2-b850-2fa536d08bc3">
28-4767-ac2c-5bfdd7c23886">


Dec 16.

Set a string in Menu page and it can cooperate across entire App, and re-weite random function set a state value under structure.

"item = menu[0].items[Int.random(in: 0...3)]"
The code is selecting the first subarray (menu[0]), then from that Json menu first section but from first item to fourth items, it's selecting a random element using Int.random(in: 0...3). This random element is then assigned to the variable item. 

Alao by use this code below
" var mainImage: String {
        name.replacingOccurrences(of: " ", with: "-").lowercased()
    }
    var randomImage: String {
        "\(mainImage)-random"
    }
    var thumbnailImage: String {
        "\(mainImage)-thumb"
    }
    var section1Image: String {
        "\(mainImage)-home"
    }
    var section2Image: String {
        "\(mainImage)-home"
    }"

to identify the image base on the variable "name" to active  the random function
<img width="529" alt="Screenshot 2023-12-06 at 9 48 33 PM" src="https://github.com/molab-itp/content-2023-Fa/assets
<img width="571" alt="Screenshot 2023-12-06 at 9 48 38 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/4301d110-b96d-4963-86a9-7d8863ddfdd7">
to make the json readable in this random function, i need to add a line of this code above.
 let menu = Bundle.main.decode([MenuSection].self, from: "menu.json")
This code essentially loads the menu data from the "menu.json" file into a Swift array of MenuSection objects, making it usable within your application.
<img width="442" alt="Screenshot 2023-12-06 at 9 39 32 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/f4672784-9732-488f-ae37-030da47466d9">



/93282772/56861474-36d7-4b31-bc6d-ca0d993bdf82">
<img width="436" alt="Screenshot 2023-12-06 at 9 39 42 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/c25dbf7a-8d02-4d45-a187-67fd6d733c25">

<img width="426" alt="Screenshot 2023-12-06 at 9 39 36 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/68a805ae-40c2-4425-bb62-a50401236635">


__________

I've alao add a alert function, when user place the oder will have a pop up windows reminder user you have successfully placed your order!


________________

Also add contact TextField in the order view page

<img width="961" alt="Screenshot 2023-12-06 at 9 52 44 PM" src="https://github.com/molab-itp/content-2023-Fa/assets/93282772/a52f6f5e-18d5-4de0-94e0-437ab32e6ede">
