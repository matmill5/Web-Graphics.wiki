Welcome to the Web-Graphics wiki!

This page serves as a more extensive overview of the Web-Graphics repository and its purpose.

This Web-Graphics repository is comprised of HTML, SVG, Processing.js, P5.js, Three.js, and Babylon.js 
web-graphic examples.  Starting with HTML Canvas, the examples and their corresponding technologies increase in complexity until they end with Babylon.js (the most complex tool).  Also included, is a final project which uses Babylon.js to render a Harley Davidson motorcycle which moves along a circuit/path.  The final project is most interesting because it renders an actual Harley Davidson motorcycle which was scanned and modeled using photogrammetry.

Photogrammetry is the process of extracting three-dimensional measurements from two-dimensional data (i.e. images).  In this case, a Cannon DSLR camera and tri-pod were used to take about 250 images of the subject (a Harley Davidson Sportster).  Afterwards, these 250 images were feed into a photogrammetry rendering tool from AutoCAD called ReCap Pro.  AutoCAD's ReCap Pro was a good tool because it offered a remote rendering service, local rendering is simply too resource intensive.

Once rendered, the 3D model was returned from AutoCAD's ReCap Pro, exported into a .OBJ file, and imported into Blender (3D modeling tool) for post-processing.  In Blender visual artifacts and other imperfections were removed/fixed.  After this type of post-processing was complete, the edited model was exported from Blender as a .GLTF file.  A prefered file type for the Babylon.js objectLoader().

Finally a simple scene was created, the edited model was loaded, and the default environment was set.  The result was this:

<table>
    <thead>
        <tr>
            <th colspan="2">Results</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><img src="https://github.com/matmill5/Web-Graphics/blob/master/HarleyDavidsonSportster.jpg" width="200" height="200"></td>
            <td><img src="https://github.com/matmill5/Web-Graphics/blob/master/HarleyRenderingScreenGrab.png" width="200" height="200"></td>
        </tr>
    </tbody>
</table>




