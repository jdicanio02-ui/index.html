# index.html
<script src="https://cdn.jsdelivr.net/npm/three@0.152.2/examples/js/loaders/GLTFLoader.js"></script>
const loader = new THREE.GLTFLoader();
loader.load('models/fighter.glb', function(gltf) {
    const fighter = gltf.scene;
    fighter.scale.set(1.5,1.5,1.5);
    fighter.position.y = 0;  // above floor
    scene.add(fighter);

    // Optional: animation mixer
    const mixer = new THREE.AnimationMixer(fighter);
    if(gltf.animations.length > 0){
        const action = mixer.clipAction(gltf.animations[0]); // first animation
        action.play();
    }

    // Update animation every frame
    const clock = new THREE.Clock();
    function animateFighter() {
        requestAnimationFrame(animateFighter);
        const delta = clock.getDelta();
        mixer.update(delta);
        renderer.render(scene, camera);
    }
    animateFighter();
});
loader.load('models/enemy.glb', function(gltf){
    const enemy = gltf.scene;
    enemy.scale.set(1.5,1.5,1.5);
    enemy.position.set(0,0,-5); // in front of player
    scene.add(enemy);
});
const floorGeo = new THREE.CylinderGeometry(10,10,0.5,8); // octagon
const floorMat = new THREE.MeshStandardMaterial({color:0x222222});
const floor = new THREE.Mesh(floorGeo, floorMat);
floor.rotation.y = Math.PI/8; // align flat
scene.add(floor);
window.addEventListener('keydown', (e) => keys[e.key.toLowerCase()] = true);
window.addEventListener('keyup', (e) => keys[e.key.toLowerCase()] = false);

function moveFighter(){
    if(keys.w) fighter.position.z -= 0.1;
    if(keys.s) fighter.position.z += 0.1;
    if(keys.a) fighter.position.x -= 0.1;
    if(keys.d) fighter.position.x += 0.1;

    if(keys.j) playPunchAnimation(); // map punch
    if(keys.k) playKickAnimation();  // map kick
}
function enemyAI(){
    const direction = new THREE.Vector3();
    direction.subVectors(fighter.position, enemy.position).normalize();
    enemy.position.add(direction.multiplyScalar(0.05));
}
