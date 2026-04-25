<script lang="ts">
    import { goto } from '$app/navigation';

    const handleClick = async () => {
        await goto('/homepage');
    };
    
</script>
<div class="w-full h-screen flex flex-col items-center justify-center">
    <div 
    class="flex flex-col item-center w-95 h-60 rounded-3xl border-8 border-slate-100 overflow-hidden"
    >
        <div class="w-full h-full grid grid-rows-4">
            <div class=" flex flex-col items-center justify-center p-5 bg-blue-500 ">
                <h1 class="text-4xl text-white font-extrabold "> Auth </h1>
            </div>
        <div class=" m-10 flex flex-col items-center justify-center p-2 pb-16">
            <input 
            type="password"
            class="border border-slate-100 rounded-4xl"/>
        </div>

        <div class=" flex flex-col items-center m-10 ">
            <button 
            class=" hover:scale-90 active:scale-110"
            onclick={handleClick}
            >
                login
            </button>
        </div>
        </div>
        </div>
</div>
        