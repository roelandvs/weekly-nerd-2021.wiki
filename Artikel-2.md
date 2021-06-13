# Progressive Enhancement
Progressive Enhancement (PE) is way of building your project that relays on a very solid foundation on which you build enhancements. You start your project solid and simple, and during the process the application will get more complicated and improved. The enhancements that you build on the foundation should only enhance the experience, and the application must run when the enhancements aren't supported. 
So every previous layer should be a fallback of an enhancement. This way you build a site that's accessible for as many people as possible. No matter if their browser doesn't support certain elements, they don't use Javascript or they use their keyboard to navigate the web, the site should work!

## How to PE
Progressive enhancement is based on three different layers:
1. The `functional` layer
2. The `reliable` layer
3. The `pleasurable` layer

I will explain these layers by showing a form I made with PE in mind.

## The functional layer
The functional layer exists of semantic HTML. This is the base of your application. It doesn't look nice, but you should be able to finish what the goal is of your site. It is very important for screen readers and people using keyboard navigation that the HTML is semantically correct.

![Screenshot 2021-06-13 at 16 54 08](https://user-images.githubusercontent.com/59770136/121812435-09528480-cc68-11eb-8424-86d13d2bb0a6.png)


## The reliable layer
In this layer you start to add CSS to the HTML. With CSS you can make the site more visually pleasing, and make it more clear for the user. You can focus on visual hierarchy, adding focal points basically everything that you can design without using Javascript. In this use case I added visual hierarchy, split the form up in small steps so the user doesn't get overloaded and made it clear for people using keyboard navigation where they are when navigating (the blue square).

![Screenshot 2021-06-13 at 17 07 26](https://user-images.githubusercontent.com/59770136/121812931-2e47f700-cc6a-11eb-9068-7e6195dc0b27.png)


## The pleasurable layer
In this layer you start to make the experience more pleasurable for the user by removing any friction and making the experience better. In the form I added a progress bar that satisfyingly animates, split the form in more clear steps, added local storage to remember the user input if they leave and I added more clear error messages to help the user. 

![Screenshot 2021-06-13 at 17 27 11](https://user-images.githubusercontent.com/59770136/121813532-a57e8a80-cc6c-11eb-8cea-11de0372e570.png)

## So why should you use PE?
Progressive Enhancement is so great because you make your application available to as many people as possible. You also get a clear view of the goal of your application by making the goal accomplishable with just HTML. You may think: my target group all have access to great internet so why make it available for bad internet? But someone may use their 3G/4G to view your site, or maybe your server has an error and the JS doesn't get served. You're not hurting anyone by making your site rock solid. 

## Sources
- [Progressive Enhancement: What It Is, And How To Use It?](https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/)
- [Understanding Progressive Enhancement](https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/)