This repository holds an ASP.NET MVC web application which offers services for the ancient Greek language using the 
[Grammophone.EnnounInference](https://github.com/grammophone/Grammophone.EnnounInference) engine and dictionary 
lookup using the [Grammophone.Lexica](https://github.com/grammophone/Grammophone.Lexica) system.

The trained model file should be placed in folder `\Ennoun Training` of the drive where the web application is deployed, as specified in the `InferenceSetup.xaml` file found in folder `Grammophone.Ennoun.Web\Configuration`.

This application requires 64 bits and a minimum memory of 12GB RAM, given the suggested trained model.
Please [enable 64 bit debugging](https://blogs.msdn.microsoft.com/rob/2013/11/14/debugging-vs2013-websites-using-64-bit-iis-express/) when debugging with IIS express, as this is not the default.

The repository contains submodules, so make sure you clone recursively.