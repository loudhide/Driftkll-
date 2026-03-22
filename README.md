/* PROJECT: Drift Kill (Sim_DKL)
   FRAMEWORK: LØÜDhide Studio / Firestore Sync
   FEATURES: Le Mans Map, Internet-Only, Mic UI
*/

// 1. CONNECTION GUARD (Game only runs if online)
function checkConnection() {
    if (!navigator.onLine) {
        alert("Drift Kill requires an active connection to initialize.");
        // Logic to freeze the simulation or return to title screen
        return false;
    }
    console.log("Connection verified. Loading Sim_DKL...");
    return true;
}

// 2. HUD / UI SETUP (Lower-Left Mic)
const micIcon = document.createElement('div');
micIcon.style.position = 'absolute';
micIcon.style.bottom = '20px';
micIcon.style.left = '20px';
micIcon.innerHTML = '<img src="mic_icon.png" width="50">'; 
// This places the voice chat button in the lower-left corner as requested.

// 3. ACCOUNT SYSTEM (Firestore Sync)
function createPlayerAccount(name, photoURL = null) {
    const playerProfile = {
        playerName: name,
        profilePic: photoURL,
        dklPoints: 1000, // Starting DKL economy
        unlockedCars: []
    };
    // Sync to Firestore logic goes here
    console.log("Profile Created for: " + name);
}

// INITIALIZE
if (checkConnection()) {
    loadMap("Le Mans");
    document.body.appendChild(micIcon);
}

