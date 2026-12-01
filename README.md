<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<title>Yeşil Vadi 3D</title>

<style>
body{
margin:0;
overflow:hidden;
font-family:Arial;
}

#ui{
position:absolute;
top:10px;
left:10px;
background:rgba(255,255,255,.9);
padding:10px;
border-radius:10px;
z-index:10;
}
</style>
</head>
<body>

<div id="ui">
🌾 Yeşil Vadi 3D<br>
WASD = Hareket<br>
E = Ekim
</div>

<script type="module">

import * as THREE from "https://unpkg.com/three@0.160.0/build/three.module.js";

const scene = new THREE.Scene();

scene.background =
new THREE.Color(0x87ceeb);

const camera =
new THREE.PerspectiveCamera(
75,
window.innerWidth/window.innerHeight,
0.1,
1000
);

const renderer =
new THREE.WebGLRenderer();

renderer.setSize(
window.innerWidth,
window.innerHeight
);

document.body.appendChild(
renderer.domElement
);

/* IŞIK */

const light =
new THREE.DirectionalLight(
0xffffff,
1
);

light.position.set(
10,
20,
10
);

scene.add(light);

scene.add(
new THREE.AmbientLight(
0xffffff,
0.6
)
);

/* ZEMİN */

const ground =
new THREE.Mesh(

new THREE.PlaneGeometry(
50,
50
),

new THREE.MeshLambertMaterial({
color:0x55aa55
})

);

ground.rotation.x =
-Math.PI/2;

scene.add(ground);

/* EV */

const house =
new THREE.Mesh(

new THREE.BoxGeometry(
3,
3,
3
),

new THREE.MeshLambertMaterial({
color:0xaa7744
})

);

house.position.set(
0,
1.5,
-8
);

scene.add(house);

/* GÖLET */

const lake =
new THREE.Mesh(

new THREE.CircleGeometry(
3,
32
),

new THREE.MeshLambertMaterial({
color:0x3399ff
})

);

lake.rotation.x =
-Math.PI/2;

lake.position.set(
8,
0.05,
0
);

scene.add(lake);

/* TARLALAR */

const fields = [];

for(let x=-4;x<0;x++){

for(let z=3;z<7;z++){

const plot =
new THREE.Mesh(

new THREE.BoxGeometry(
1,
0.2,
1
),

new THREE.MeshLambertMaterial({
color:0x6b4423
})

);

plot.position.set(
x,
0.1,
z
);

plot.userData.crop=false;

scene.add(plot);

fields.push(plot);

}

}

/* AĞAÇLAR */

for(let i=0;i<20;i++){

const trunk =
new THREE.Mesh(

new THREE.CylinderGeometry(
0.2,
0.2,
1
),

new THREE.MeshLambertMaterial({
color:0x885522
})

);

const leaves =
new THREE.Mesh(

new THREE.SphereGeometry(
0.8
),

new THREE.MeshLambertMaterial({
color:0x228822
})

);

const x =
(Math.random()*40)-20;

const z =
(Math.random()*40)-20;

trunk.position.set(
x,
0.5,
z
);

leaves.position.set(
x,
1.6,
z
);

scene.add(trunk);
scene.add(leaves);

}

/* OYUNCU */

const player =
new THREE.Mesh(

new THREE.BoxGeometry(
1,
2,
1
),

new THREE.MeshLambertMaterial({
color:0x3366ff
})

);

player.position.y=1;

scene.add(player);

/* HAREKET */

const keys={};

document.addEventListener(
"keydown",
e=>{

keys[e.key.toLowerCase()]=true;

if(e.key.toLowerCase()==="e"){

plantCrop();

}

});

document.addEventListener(
"keyup",
e=>{

keys[e.key.toLowerCase()]=false;

});

/* EKİM */

function plantCrop(){

let nearest=null;
let distance=2;

fields.forEach(field=>{

const d=
player.position.distanceTo(
field.position
);

if(d<distance){

distance=d;
nearest=field;

}

});

if(
nearest &&
!nearest.userData.crop
){

nearest.userData.crop=true;

const crop =
new THREE.Mesh(

new THREE.CylinderGeometry(
0.1,
0.1,
1
),

new THREE.MeshLambertMaterial({
color:0x22aa22
})

);

crop.position.set(
nearest.position.x,
0.7,
nearest.position.z
);

scene.add(crop);

nearest.userData.cropMesh =
crop;

}

}

/* OYUN DÖNGÜSÜ */

function animate(){

requestAnimationFrame(
animate
);

const speed=0.1;

if(keys["w"])
player.position.z-=speed;

if(keys["s"])
player.position.z+=speed;

if(keys["a"])
player.position.x-=speed;

if(keys["d"])
player.position.x+=speed;

/* KAMERA */

camera.position.x=
player.position.x;

camera.position.y=8;

camera.position.z=
player.position.z+8;

camera.lookAt(
player.position
);

renderer.render(
scene,
camera
);

}

animate();

window.addEventListener(
"resize",
()=>{

camera.aspect=
window.innerWidth/
window.innerHeight;

camera.updateProjectionMatrix();

renderer.setSize(
window.innerWidth,
window.innerHeight
);

}
);

</script>

</body>
</html>

