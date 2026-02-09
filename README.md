# index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>UFC 3D Prototype</title>
  <style>
    body { margin: 0; overflow: hidden; background: #111; }
  </style>
</head>
<body>

<script src="https://cdn.jsdelivr.net/npm/three@0.152.2/build/three.min.js"></script>

<script>
// Scene, camera, renderer
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x222222);

const camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);
camera.position.set(0,5,10);

const renderer = new THREE.WebGLRenderer({antialias:true});
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// Lights
const ambient = new THREE.AmbientLight(0xffffff, 0.5);
scene.add(ambient);

const directional = new THREE.DirectionalLight(0xffffff, 1);
directional.position.set(5,10,7);
scene.add(directional);

// Floor (octagon placeholder)
const floorGeometry = new THREE.CircleGeometry(10, 8);
const floorMaterial = new THREE.MeshStandardMaterial({color:0x555555});
const floor = new THREE.Mesh(floorGeometry, floorMaterial);
floor.rotation.x = -Math.PI/2;
scene.add(floor);

// Fighter cube
const fighterGeometry = new THREE.BoxGeometry(1,2,1);
const fighterMaterial = new THREE.MeshStandardMaterial({color:0x0066ff});
const fighter = new THREE.Mesh(fighterGeometry, fighterMaterial);
fighter.position.y = 1; // cube is half height above floor
scene.add(fighter);

// Controls
const keys = {};
window.addEventListener("keydown", e => keys[e.key.toLowerCase()] = true);
window.addEventListener("keyup", e => keys[e.key.toLowerCase()] = false);

// Animation loop
function animate() {
  requestAnimationFrame(animate);

  if(keys.w) fighter.position.z -= 0.1;
  if(keys.s) fighter.position.z += 0.1;
  if(keys.a) fighter.position.x -= 0.1;
  if(keys.d) fighter.position.x += 0.1;

  camera.lookAt(fighter.position);
  renderer.render(scene, camera);
}
animate();

// Handle resize
window.addEventListener("resize", () => {
  camera.aspect = window.innerWidth/window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});

</script>
</body>
</html>
