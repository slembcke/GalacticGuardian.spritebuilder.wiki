# Galactic Guardian Design Notes (ROUGH DRAFT)

* [Introduction](#intro)
* [Distortion Effects](#distortion)
* [Burning Sprites](#burn)
* [Mac Support](#mac)
* [Game Controller Support](#controller)

## [Introduction:](id:intro)

Galactic Guardian is a free, MIT licensed example project for Cocos2D and SpriteBuilder. Near the end of 2014 I took a week off from regular Cocos2D development to make an example game. In the months before that, I had spent a lot of time in the very lowest bowels of Cocos2D to add Metal rendering support. I realized that I hadn't made any sample code since the spring. That's too long! What good are new features if there isn't good example content to show how to use them?

I had a few goals in mind when creating the project.

* Use lots of shader effects. The shader API in v3.1 and up is *much* easier to use than previous versions. Also, implementing effects is one of my favorite game development tasks! :D
* Mix tightly controlled objects with free floating objects without making the physics engine unhappy. I see a lot of people struggle with this, so I thought it would be good to have more example content.
* Cocos2D's Mac support is often overlooked. It's always been sort of a second class citizen. I wanted a reason to force myself to use it, and have an example project showing how to avoid some of its quirks.
* I have two MFi game controllers for my iOS devices, but have barely written any code to use them. I love the feel of game controllers and want to encourage other Cocos2D developers to support them.
* Make a relatively complete game. A nice splash screen, menus, actual progression, etc. It's easy to make a framework that supports prototyping, but making complete games requires a lot more functionality.
* Use SpriteBuilder more heavily. I work primarily on the core Cocos2D code, and don't use SpriteBuilder on a daily basis.

Putting all of these goals together, I decided to make a twin stick shooter. It was a game type that I enjoy, that would be easy to make progress on, and easy to add eye candy to. I opened up the fantastic [kenney.nl prototyping art](http://kenney.nl/assets), copied their space and UI assets into a new SpriteBuilder project and got to work!

## [Distortion Effects:](id:distortion)

Fullscreen effects can be very expensive. So how did I get Galactic Guardian's fullscreen distortion effect to work so well even on weaker hardware like an iPad 2? I cheated! Mobile GPUs are not very fast compared to their console or desktop brethren, and when making 2D games it's easy to use too much fillrate (draw too many pixels). A couple months earlier I had an interesting thought about combining parallax mapping and screen distortions into a single shader pass.

Parallax layers are pretty basic effect used in 2D games, but it's surprisingly expensive on mobile GPUs. Each alpha blended layer tends to touch every pixel on the display (even the transparent ones). Parallax mapping is an interesting alternative where you take a single texture and a height field and distort the texture as if it was warped onto that height map. This gives you the illusion of depth while drawing each pixel only once. This frees up GPU time to draw other fun effects.

How about distortions. They look cool and are really quite easy to implement. Basically it works by using a render texture to create a distortion map each frame. Then you use that distortion map to warp another texture in fragment shader. The problem on mobile GPUs is, again that you can easily draw too many pixels. You have to draw the entire screen into a render texture, draw the distortion map, then apply the distortions to the scene texture. That's a lot of extra pixel processing!

Now, both the parallax mapping and distortion effects "warp a texture" when they draw it. That's really the core of my idea. Since both of the effects are just applying distortion to a texture lookup, I figured it would work well to combine both effects into the same pass for the background. Now we have something that is very mobile friendly. Each pixel drawn for the background only needs to make two direct and one indirect texture read and a single write. Not bad.

### How it works:

Here is a screenshot of the title screen with the distortion effect applied. It's hard to tell from a non-animated screenshot, so run the game already!

![distortions](Distortions.png)

The background node keeps a special offscreen node that it renders into a render texture for the distortion map. The distortion map looks something like this. If you go to the options menu, you can enable the debug mode for the distortions and see it for yourself.

![distortion map](DistortionMap.png)

[See the code here](https://github.com/slembcke/GalacticGuardian.spritebuilder/blob/master/Source/NebulaBackground.m)

You'll first notice that it's a dirty yellow color. That's no coincidence. That color is (0.5, 0.5, 0.0). Since the red channel controls the distortion on the x-axis and the green on the y-axis, half red half green means not to apply any distortion.

So how do you go about drawing a distortion map? Well, you just need a bunch of sprites or particles. Everything drawn into the distortion map uses the following texture. It's just a red gradient on the x-axis, a green gradient on the y-axis and a radial gradient in the alpha. The distortions for the title screen is just a particle effect I threw together in SpriteBuilder. 

![distortion texture](DistortionTexture.png)

To apply the parallax mapping, I just need to add it to the distortion map values before sampling the background texture. The parallax distortion idea is quite simple. For each pixel, read from the depth map. If it's far away, scale the texture down by distorting it towards the center of the screen. Notice how the distortion map above is more green on the left side? There isn't much red there because the parallax mapping is pushing the texture coordinates even farther to the left to squish that part of the texture more and make it look farther away.

Now, I said something about cheating? Notice that the words on the title screen aren't distorted, only the background texture. This might not seem like that big of a deal, but means that I don't need to draw the entire screen into a render texture and then distort it when I copy it to the screen. This saves about half of the work the GPU needs to do, and that's a lot.

Another optimization is that the distortion map is 1/4 of the resolution of the screen. This doesn't affect the quality by much, but it does reduce the fillrate usage by a factor of 16. This makes it possible to draw a lot of very large sprites into the distortion map without affecting performance by much. 

You can see the [vertex](https://github.com/slembcke/GalacticGuardian.spritebuilder/blob/master/Source/Resources/Nebula.vsh) and [fragment](https://github.com/slembcke/GalacticGuardian.spritebuilder/blob/master/Source/Resources/Nebula.fsh) shaders here.

## [Burning Sprites:](id:burn)

![burning sprites](BurnShader.png)

This was a fun effect. Though it doesn't look nearly as cool in screenshots.

Its easiest to explain this with an example. First, we need a noise texture. I just used Photoshop's "Clouds" filter, but other kinds of noise might look better (perlin or turbulence maybe?).

![noise](BurnNoise.png)

Think of this as a height map. The dark spots are valleys and the white parts mountains. Now fill up the valley with water, and add a beach. Something like this:

![gradient](BurnMap.png)

This isn't too far from what the burn shader is doing. The water and beach are just thresholds. Make the water a transparency mask that clips the sprite, and the beach is the region that makes it glow. It's a gradient map.

You can see the [fragment shader code here](https://github.com/slembcke/GalacticGuardian.spritebuilder/blob/master/Source/Resources/BurnSprite.fsh).

There is one catch though. When you destroy a ship, it breaks into a lot of burning pieces. Applying custom shader uniforms to a sprite makes it as unbatchable by the renderer. Fortunately there is a second way to pass uniforms to a shader if the values are shared by all instances in the scene. We can set up most of the uniform values for the shader as shader globals. To pass the burn threshold value for each sprite, I repurposed the sprite's alpha channel. A sprite's color doesn't affect batching since it's passed as a vertex attribute to the GPU. It also means that I could use CCActionFadeOut to implement the burn animation. Convenient!

## [Mac Support:](id:mac)

Both Cocos2D and SpriteBuilder were iOS focused when they were created. They do support Mac, but it's a pretty shakey. Other than the interactive test application that I maintain for Cocos2D, I had never actually used the Mac version... I figured I should fix that!

90% of the work to support Mac ended up going into the [app delegate](https://github.com/slembcke/GalacticGuardian.spritebuilder/blob/master/Source/Platforms/Mac/AppDelegate.m#L38). I put some care into sizing the window nicely since it can't easily be resized later.

The default setup will load 1x art on a Mac, and 2x art on a retina Mac. This doesn't really make a lot of sense since the lowest resolution Mac you are likely to find has a screen bigger than a retina iPhone. With a little work, it's possible to make it load the 2x and 4x art instead. All the iOS device references make it all very odd though. I'm definitely looking forward to the more generic (and powerful) asset loading setup in Cocos2D v4.

One big problem. There is no keyboard support in Cocos2D v3. Even if there was, the game was designed for joysticks and would be very hard to play using WASD. You just can't play a dual stick shooter with virtual controls and a mouse. :( That leads us into the next section. Game controllers.

## [Game Controller Support:](id:controller)

I got game controllers working pretty early on using Apple's GameController API. This is the most complete project I've used it for, and I have to say that I really like it. It's pretty easy to use and very flexible.

Theoretically it works on Mac too, but I can't get my bluetooth MFi controller to stay connected to my Mac for more than 10 seconds. I suspect they aren't even HID compatible so they would only work in games that used the brand new GameController APIs instead of the old HID ones. So... probably not even useful. That's a bummer, because it would be nice to use the same controller API on both iOS and Mac. 

*BUT WAIT THERE'S MORE*

One nice thing about the GameController API is that it has first class support for snapshots. This makes it easy to pass controller data over the network or save it to disk and replay it later. The snapshot objects are subclasses of the regular gamepad classes, so you can substitute one for the other without any issue. It occurred to me that you could use this functionality to wrap a HID controller. From that point, it only took me a couple hours to have a completely working GCController class that worked with my PlayStation controller. (I don't own a PlayStation, I just like gamepads a lot) Adding support for Xbox and PS3 controllers should be really easy. AFAIK, that covers a *huge* percentage of game controllers used with Macs. A default profile will probably "just work" with the majority of remaining USB controllers. Best of all, to support this, the only thing you need to do is call `[CCController controllers]` instead of `[GCController controllers]`.

[CCController.m](https://github.com/slembcke/GalacticGuardian.spritebuilder/blob/master/Source/CCController.m)

Since it ended up being less than 300 lines of code, I'm pretty seriously considering adding it to Cocos2D officially. Even better, Apportable appears to have an implementation of GameController.framework on Android as well. It would be pretty neat to support microconsoles with Cocos2D. I'm excited for the possibilities! :D
