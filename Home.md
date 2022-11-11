Welcome to the sr_stacker wiki!

this is a single image of saturn . I took 250 images with 200ms shutter time . I used modified binoculars with one of the eye-pieces replaced by the raspi pi hq camera .
![saturn_single_picture](https://user-images.githubusercontent.com/113038299/200122462-822da651-e579-4ea4-bcc3-ff6149931a42.png)

after registering with select_star . I used "drizzle -zoom 4 -square 2 register_g1.txt" to create this image

![saturn_drizzled_with_zoom4](https://user-images.githubusercontent.com/113038299/200122473-45a64fe1-7799-49e7-a058-8a4514d0f2c4.png)

then I created a point spread function from a moon of saturn using select_star . the next image was created with cg_deconvol -lambda 0.5 -loops 50 -psf_pgm  -o saturn_g_zoom4.pgm saturn_drizzled_g_zoom4.pgm .

![saturn_with_deconvolution](https://user-images.githubusercontent.com/113038299/200122495-2e32cd08-15ff-4624-b9fb-a20d731b9d6e.png)
here a picture of the moon . ( improved with conjugate gradient method )


![moon_20210617_2214_cg](https://user-images.githubusercontent.com/113038299/200163889-e6de9ed3-79c0-4f6a-90b0-1d27ca7
![saturn3](https://user-images.githubusercontent.com/113038299/201395191-28d46d56-b025-496b-9213-c353009d6869.png)
ed65b.png)

![saturn2](https://user-images.githubusercontent.com/113038299/201395235-8da02c9f-dfc4-4146-8f70-5a6075fba701.png)


