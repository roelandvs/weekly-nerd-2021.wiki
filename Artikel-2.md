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
In this layer you start to make the experience 