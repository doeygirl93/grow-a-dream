<script lang="ts">
    // mock data
    let dreams = $state([
    {
        id: 1, 
        name: "Toxic Yuri nightmare", 
        desc: "i tried to turn a straight gurl gay but she ended up leaving me a for a man who didn't like me back :c", 
        x: 20, y: 70,
        comments: [
            { id: 101, user: "Reem", text: "i fawkking hate toxic yuri fml" },
            { id: 102, user: "Zrl", text: "ugh i had a nightmare i got stuck in a dream and faced twink death"}
        ]
    },
]);

    // ts is what to determine if some parts of the UI show or now
    let isZoomed = $state(false);
    let showAddDreamMenu = $state(false);
    let selectFlower = $state(null); // fow the spefic flower u wanna zoom/clicl in on
    let showGarden =  $state(false); 

    // Varibles for the backend
    let dreamName = $state("");
    let dreamDesc = $state("");

    // basically the function that loop
    function publishDreams() {
        if (!dreamName || !dreamDesc) return; // returns if dream name or desc is empty

        // data in each dream
        const newFlower = {
            id: Date.now(), //placeholder id
            name: dreamName,
            desc: dreamDesc,
            x:Math.random(), //make it that it don't touch edges some how
            y: Math.random(), // make it appear in bottem
            comments: [] 
        };

        // updates list and adds the new dream
        dreams = [...dreams, newFlower];
        // clears up the stuff so that it shows up empty and ready for input next time

        dreamName = "";
        dreamDesc = "";
        showAddDreamMenu = false;
    }


    
</script>

<svelte:head>
	<title>Garden</title>
	<meta name="description" content="Main page" />
</svelte:head>

<main class="relative w-full h-screen bg-amber-200 overflow-hidden font-sans">
    <!-- main thing in the middle of the screen-->
    <div class="aboslute absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 flex flex-col items-center">
        <button
        onclick={() => isZoomed = true}
        class = " transition-all duration-1500 ease-in-out transform size-32 bg-white rounded-full flex items-center justify-center text-4xl {isZoomed ? 'scale-[3] translate-y-[-10%]':'scale-100'}"
        > 
        main chracter

        </button>

    </div>

    {#if isZoomed}
        <div
            class="mb-24 flex flex-col">
            <button
                onclick={() => showAddDreamMenu = true}
                class="rounded-2xl px-6 py-2 bg-blue-500 border border-slate-200">
                Journal Dream
            </button>
            <button
                class="rounded-2xl px-6 py-2 bg-blue-500 border border-slate-200">
                Analyze Dreams
            </button>
            <button
                class="rounded-2xl px-6 py-2 bg-blue-500 border border-slate-200">
                Teleport to Garden
            </button>
            
            
        </div>
    {/if}
</main>