<script lang="ts">
    import { Mail } from '@lucide/svelte';
    import { PhoneCall } from '@lucide/svelte';
    import { X } from '@lucide/svelte';
</script>
<div class=" bg-mauve-800">
    <div class="bg-mauve-400 border-2 border-mauve-300 h-10 flex items-center justify-center">
        <img class="h-10 w-30" src="src/lib/assets/testani.gif" alt="idk"/>
        <h1 class="mx-4 text-xl text-mauve-900 font-bold font-mono">Kimmy's Resume</h1>
        <img class="h-10 w-30" src="src/lib/assets/testani.gif" alt="idk"/>
    </div>
    <div class="flex flex-wrap my-4 mx-4">
        <div class="h-44 w-40 flex-col border-2 border-pink-300 mx-8">
            <div class="bg-pink-400 h-6 w-full flex justify-between items-center">
                <h1 class="font-mono text-pink-900 mx-2">me.png</h1>
                <X class="text-pink-900"/>
            </div>
            <img src="src/lib/assets/car1.png" class="w-full" alt="me">
        </div>
        <div class="ml-8">
            <div class="bg-pink-200 h-44 w-222 flex border-2 border-pink-300">
            <div class="bg-pink-400 h-6 w-full flex justify-between">
                <h1 class="font-mono text-pink-900 mx-2">idk.txt</h1>
                <X class="text-pink-900"/>
            </div>
        </div>
        </div>
    </div>
    <div class="flex flex-wrap justify-center mx-4">
        <div class="bg-pink-200 mx-4 h-100 w-100 border-2 border-pink-300">
            <div class="bg-pink-500 h-6 w-full flex justify-between">
                <h1 class="font-mono text-pink-900 mx-2">little-overview.txt</h1>
                <X class="text-pink-900"/>
            </div>
            <p class="p-2 h-90 text-pink-700 font-mono items-center flex">
                Hello! My name Kimberly Robbins. I'm a computer science student fascinated by programming,
            and I love to add a splash of creativity to my work. My favorite thing to do when it comes to
            coding is make it feel fun and enjoyable. A lot of sites I see today are pretty plain, I would love
            to bring back MySpace aesthetic sites. I am also into game development! I have some experience
            with mainly Unity, and I've done both coding and art design for a game I worked on in college.
            Small fun fact as I'm sure you can see, my favorite color is pink. :)</p>
        </div>
        <div class="bg-pink-200 mx-4 my-8 h-110 w-160 flex border-2 border-pink-300">
            <div class="bg-pink-400 h-6 w-full flex justify-between">
                <h1 class="font-mono text-pink-900 mx-2">education-and-experience.txt</h1>
                <X class="text-pink-900"/>
            </div>
        </div>
    </div>
    
</div>  