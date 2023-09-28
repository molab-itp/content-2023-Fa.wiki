# 01 Homework
## 1.1 Swift Fundamentals
I watched the Swift 100 days to day 2 and starting to look through Swift look book for most what I need and build the text art. This week has been a bit chaotic with my course registration, but I'll start spending more time int the following weeks).<br>
>⏰ : 4hr in total<br>


## 1.2 Text Art Playground
Uploaded to class wiki 
[Forest & Rabbit](https://github.com/junebee66/molab-2023/tree/main/Week01) </br>

![](https://github.com/junebee66/molab-2023/blob/main/Week01/images/forest-rabbit-demo.png)

```
func drawTree(height: Int) -> [String] {
    var tree = [String]()

    for i in 1...height {
        let spaces = String(repeating: " ", count: height - i)
        let stars = String(repeating: "*", count: 2 * i - 1)
        let treeRow = spaces + stars
        tree.append(treeRow)
    }

    // Draw the tree trunk
    let trunkSpaces = String(repeating: " ", count: height - 1)
    let trunk = trunkSpaces + "|"
    tree.append(trunk)

    return tree
}

func drawForest(numTrees: Int, treeHeight: Int) {
    // Create an array to store the trees
    var allTrees = [[String]]()

    // Generate the trees
    for _ in 1...numTrees {
        let tree = drawTree(height: treeHeight)
        allTrees.append(tree)
    }

    // Define the rabbit emoji
    let rabbit = "🧚‍♀️"

    // Calculate the width of each tree row
    let rowWidth = (treeHeight * 2) + 1

    // Print the forest with the rabbit
    for i in 0..<treeHeight + 1 {
        var row = ""
        for tree in allTrees {
            if i < tree.count {
                row += tree[i]
                let extraSpaces = rowWidth - tree[i].count
                row += String(repeating: " ", count: extraSpaces + 3) // Adjust spacing as needed
            } else {
                row += String(repeating: " ", count: rowWidth + 3)
            }
        }
        if i == treeHeight / 2 {
            row += rabbit
        }
        print(row)
    }
}
drawForest(numTrees: 5, treeHeight: 6) // Adjust the numb

print ("🌱🌱🌱🌱🌱🐇🌱🌱🌷🌱🌱🌱🌷🌱🌱🌱🌱🦔🌱🌱🌷🌱🌱🌱🌷🌱🌱🌱🌱🐿️🌱🦔🌱🌱🌷🌱🌱🌱🌷🌱🌱")
print ("🌱🌱🌱🌱🌱🐇🌱🌱🌷🌱🌱🌱🌱🌱🌷🌱🌱🌱🌱🐿️🌱🦔🌱🌱🌷🌱🌱🌱🌷🌱🌱")
```
# 01 Class Post
### 💛 Favorite App
This might be weird but my favorite app on my phone is my "Bank of America" app. It is the only app that I feel like the UI really makes sense and actually makes complicated tasks a lot easier.
### ⭐️ Project Idea: </br>
* Mobile Integration for VR (Vision Pro) 
* No Code for Vision OS <br>
<br>
<br>

# 02 Homework
## 2.0 Question
⚠️ Is anyone also experincing problems with downloading the IOS 17.0 Simulator? I see a lot of people talking about it on the Apple's forum since yesterday. It seems like Apple hasn't done anything about it, but it is preventing me from seeing the UI images I coded in the playground (I couldn't run it...) If anyone has a solution, please let me know! my email is jmb10035@nyu.edu

[🔴 Apple Forum](https://developer.apple.com/forums/thread/737648) <br>
 <br>
I found the SOLUTION!!! You can just follow the answer in this Stackoverflow post: <br>
[💡 iOS 17.0 Simulator (21A328) Failed with HTTP status 400: bad request](https://stackoverflow.com/questions/77133646/ios-17-0-simulator-21a328-failed-with-http-status-400-bad-request)

![](https://github.com/junebee66/molab-2023/blob/main/Week02/sources/Screenshot%202023-09-20%20at%2012.25.43%20PM.png)

## 2.1 Swift Graphics 2D & 3D Learning
This is the directions I went on for this assignment <br>
→ 2D graphics > 2D graphics animation > 3D viewer > 3D in different colors > Generative 3D

I might be a little off topic for this assignment because I went into the rabbit hole of 3D. I was interested in how the 3D geometry rendering ability of swift is capable of since I will be doing the AR and VR integration for the final project. <br>

🤲🏻 For people who are interested, I used [SceneKit](https://developer.apple.com/documentation/scenekit/) for this project

![](https://github.com/junebee66/molab-2023/blob/main/Week02/sources/graphic.png)
![](https://github.com/junebee66/molab-2023/blob/main/Week02/sources/3DSpheres_1.gif)
![](https://github.com/junebee66/molab-2023/blob/main/Week02/sources/3dSpheresFloating_1.gif)
![](https://github.com/junebee66/molab-2023/blob/main/Week02/sources/3DModelColor_1.gif)
![](https://github.com/junebee66/molab-2023/blob/main/Week02/sources/3dModelMaterial_1.gif)
![](https://github.com/junebee66/molab-2023/blob/main/Week02/sources/3dBoxesFloating.gif)

I’m planning on dive deeper into the AR kit and vision OS data transfer compatibility with IOS for future homework assignments.

# 03 Homework
## 3.1 Swift ARKit Exploration & Problems
I've been a little buzy this week but was still able to catch up the 100 days of Swift to Day 15. I've been exploring the AR kit on my own too to prepare for my final project. However, I've been having problems to find the Reality Composer Pro on my Xcode > Developer Tool, so I just hard coded most things which is (not gonna lie) a bit tedious.. 

## 3.2 Placing, Animating, Converting 3D Objects

![](https://github.com/junebee66/molab-2023/blob/main/Week03/source/leaves.gif)

![](https://github.com/junebee66/molab-2023/blob/main/Week03/source/AR_Butterfly.gif)
![](https://github.com/junebee66/molab-2023/blob/main/Week03/source/AR_Box.gif)
![](https://github.com/junebee66/molab-2023/blob/main/Week03/source/AR_ball.gif)
![](https://github.com/junebee66/molab-2023/blob/main/Week03/source/AR_Draw.gif)


