# Personal-Narrative-Project
This project highlights my passions that I have enjoyed and also the goals that I hope to reach in the future.
# Unit 5 - Personal Narrative / Interest Animation

## Introduction

Images are often used to portray our personal experiences and interests. We also use image filters and effects to change or enhance the mood of an image. When combined into collages and presentations, these images tell a story about who we are and what is important to us. Your goal is to create an animation using The Theater and Scene API that consists of images of your personal experiences and/or interests. In this animation, you will incorporate data related to these experiences and/or interests that can be organized in a 2D array, and use image filters and effects to change or enhance the mood of your images.
## Requirements

Use your knowledge of object-oriented programming, two-dimensional (2D) arrays, and algorithms to create your personal narrative collage or animation:
- **Write Scene subclasses** – Create two Scene subclasses: either two core parts of your personal life, or two components of a personal interest. Each class must contain a constructor and private instance variable with data related to the scene
- **Create at least two 2D arrays** – Create at least two 2D arrays to store the data that will make up your visualization.
Implement algorithms – Implement one or more algorithms that use loops and logic that operate on the data in your 2D arrays.
- **Create a visualization** – Create an animation that conveys the story of the data by illustrating the patterns or relationships in the data.
- **Image Filters** – Utilize the image filters created in this unit (and possible new filters) that show a personal flare to the images used in your animation.
- **Document your code** – Use comments to explain the purpose of the methods and code segments and note any preconditions and postconditions.

## UML Diagram

Put an image of your UML Diagram here. Upload the image of your UML Diagram to your repository, then use the Markdown syntax to insert your image here. Make sure your image file name is one work, otherwise it might not properly get displayed on this README.

![UML Diagram for my project]![alt text](5394d498-57f2-48d6-bb1a-18a15e07a734.png)

## Video

Record a short video of your story to display here on your README. You can do this by:

- Screen record your project running on Code.org.
- Upload that recording to YouTube.
- Take a thumbnail for your image.
- Upload the thumbnail image to your repo.
- Use the following markdown

[![Thumbnail for my projet]![alt text](<Screenshot 2026-02-22 215940.png>)]([youtube-URL-here](https://youtu.be/A7OFaAEomWg))

## Story Description

Write a description of the story that your animation showcases. Give additional context for your story here in the case your animation is more abstract and only has images and little text. Lastly, include what data in your project is represented in 2D arrays and how those directly relate to the story your animation showcases.

My animation tells the story of who I am, where I come from, and what I hope to achieve in the future. The animation is divided into two scenes.

In Scene One, the focus is on my identity and personal interests. The images represent important parts of my life: Vietnam as my home country, swimming as a passion, building Legos as a relaxing hobby, and volleyball as my current favorite sport. Each image is shown first in its original form and then enhanced with a saturation filter. This visually emphasizes how meaningful these memories and activities are to me. The increasing color intensity symbolizes pride, passion, and personal importance.

In Scene Two, the focus shifts toward my goals and mindset. The images represent my dream car, my dream PC setup, my goal of achieving a 7:45 mile time, and staying positive. After displaying each image normally, a negative filter is applied. This contrast represents challenges, obstacles, and the idea that life is not always perfect. However, despite the inversion of colors, the caption remains the same — symbolizing that my goals and positivity remain constant even when circumstances change.

Overall, the animation moves from identity (who I am) to ambition (who I want to become), using visual effects to strengthen the emotional meaning behind each image.

The project uses 2D arrays of pixels (Pixel[][]) inside the ImagePlus class.

Each image is made of rows and columns of pixels. The filters loop through this 2D array to change every pixel’s color. This directly connects to the story because changing the pixel colors changes the mood and meaning of each image.

Scene One also uses a 2D array of ImageFilter objects (ImageFilter[][] images) to organize images.

## Image Filter Analysis

Choose at least 2 filters used in your animation to explain how the pixels are modified. If you created a new image filter that was not one of the ones from this unit, make sure to explain and analyze that filter(s) before choosing ones that came from this unit.


1. The saturate() method increases color intensity.

It:

- Gets each pixel’s red, green, and blue values

- Calculates an average

- Adjusts the color values

- Updates the pixel

This makes the image more vivid. In the story, it represents pride, passion, and energy.


2. The makeNegative() method inverts colors by subtracting each RGB value from 255.

Example:

newRed = 255 - red

This creates the opposite color. In the story, it represents challenges and contrast, showing that even when things flip, my goals remain the same.