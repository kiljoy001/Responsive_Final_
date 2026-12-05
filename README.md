# Responsive_Final_

ASP.NET MVC 5 site built as the final project for a responsive design class.
The pages present a fan site for the anime *Space Battleship Yamato*, with
responsive Bootstrap 4 layout and a few custom stylesheets.

## What it does

- `HomeController` exposes `Index`, `Story`, `Crew`, `Creators`, `Ship` and
  `Rationale`.
- `Views/Home/Index.cshtml` links to those sections and embeds a YouTube video
  in a responsive container.
- `Views/Home/Story.cshtml`, `Crew.cshtml`, `Creators.cshtml`, `Ship.cshtml` and
  `Rationale.cshtml` hold the section content.
- A Bootswatch 4.3.1 build of Bootstrap, plus jQuery 3.3.1, is vendored under
  `Content/` and `Scripts/`. `App_Start/BundleConfig.cs` bundles
  `bootstrap.css`, `Site.css`, `Video.css`, `Crew.css` and `Montserrat.css`.
- The default MVC route is `{controller}/{action}/{id}`, with
  `Home/Index` as the default.

## Layout

```
The_Final.sln
The_Final/
  App_Start/        BundleConfig, FilterConfig, RouteConfig
  Content/          Bootswatch/Bootstrap 4.3.1, Site.css, Video.css, Crew.css, Montserrat.css
  Controllers/      HomeController.cs
  Properties/       AssemblyInfo, a Web Deploy publish profile
  Scripts/          jQuery, Bootstrap, Popper, Modernizr, validation
  Views/Home/       Index, Story, Crew, Creators, Ship, Rationale, About, Contact
  Views/Shared/     _Layout.cshtml, Error.cshtml
```

## Requirements

- Visual Studio 2017 or later (the solution header is "Visual Studio 15").
- .NET Framework 4.6.1, as set in `The_Final.csproj`.
- IIS Express, which Visual Studio configures for MVC projects.

## Build / Run

Open `The_Final.sln` in Visual Studio, build the solution, and start the
`The_Final` project. The site opens on the home page; the section pages are
reachable at `/Home/Story`, `/Home/Crew`, `/Home/Creators`, `/Home/Ship` and
`/Home/Rationale`.

## Tests

No test project or test files are present.

## Status / Notes

- No license file is present.
- The repository also contains a Web Deploy publish profile for the project.
- `Views/Home/About.cshtml` and `Contact.cshtml` exist but have no matching
  controller actions.
