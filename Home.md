  2014-10-05
  
  <p>VoxelDesc is a voxel editor driven by a command line, for Java 6 and 7, with 2.5D graphics and powerful scripting.

  <p>Typical voxel editors would have you place every single voxel by clicking with the mouse, which is slow, repetitive and error-prone. All the tedium of Minecraft with none of the fun! By contrast, VoxelDesc allows you to say things like <code>scene.color(red).from(-2, -2, -2).fill(4, 4, 4)</code>. This is not for everyone. But in the right hands, it should enable the creation of sophisticated scenes.

  <h2>Quick start</h2>
  
  <p>Type the following at the command line (press Enter each time):</p>
  
  <code><pre>
        camera.moveTo(0, 15, -30);
        scene.color(red).from(-4, -4, -4).fill(4, 4, 4);
        scene.color(green).from(-2, -2, -2).fill(4, 4, 4);
        scene.color(blue).from(0, 0, 0).fill(4, 4, 4);
  </pre></code>
  
  <p>Ta-daa! You're off to a good start! Now go click all the buttons
  and see what they do.
 
  <h2>Table of contents</h2>
  
  <ul>
   <li>[[Advanced example]]
   <li>[[Features and limitations]]
   <li>
    [[Predefined objects]]
    <ul>
     <li>[[Scene|Scene object]]
     <li>[[Camera|Camera object]]
     <li>[[Canvas|Canvas object]]
     <li>[[App|App object]]
     <li>[[Console|Console object]]
    </ul>
   </li>
  </ul>
