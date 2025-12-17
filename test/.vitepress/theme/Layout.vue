<script setup>
import { useData } from 'vitepress'
import { data as posts } from '../../posts.data.js'

// https://vitepress.dev/reference/runtime-api#usedata
const { site, frontmatter } = useData()
</script>

<template>
    <head><link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@24,400,0,0&icon_names=close,content_copy,menu" /></head>
    <header class="header">
        <nav>
            <input type="checkbox" class="sidemenu-check" id="sidemenu-check">
            <label for="sidemenu-check" id="sidemenu-btn" class="sidemenu-btn"></label>
            <ul class="nav_vert">
                <li>
                    <a href="/">Home</a>
                </li>
                <li>
                    <a href="/gamemodes/">Gamemodes</a>
                </li>
                <li>
                    <a href="/ranks/">Store</a>
                </li>
                <li>
                    <a href="/staffs/">Staffs</a>
                </li>
                <li class="link_logo">
                    <a href="https://youtube.com/@reimuJP" target="_blank"><img src="./assets/images/svg/youtube.svg" style="width: 2rem; height: 2rem;"></a>
                </li>
                <li class="link_logo">
                    <a href="https://discord.gg/ZVsbSjgM44" target="_blank"><img src="./assets/images/svg/discord.svg" style="width: 2rem; height: 2rem;"></a>
                </li>
                <li class="link_logo">
                    <a href="https://scratch.mit.edu/studios/50812227/curators" target="_blank"><img src="./assets/images/svg/scratch.svg" style="width: 2.5rem; height: 2.5rem;"></a>
                </li>
            </ul>
            <ul class="nav_horiz">
                <li>
                    <a href="/">Home</a>
                </li>
                <li>
                    <a href="/gamemodes/">Gamemodes</a>
                </li>
                <li>
                    <a href="/ranks/">Store</a>
                </li>
                <li>
                    <a href="/staffs/">Staffs</a>
                </li>
                <div>
                    <li class="link_logo">
                        <a href="https://youtube.com/@reimuJP" target="_blank"><img src="./assets/images/svg/youtube.svg" style="width: 2rem; height: 2rem;"></a>
                    </li>
                    <li class="link_logo">
                        <a href="https://discord.gg/ZVsbSjgM44" target="_blank"><img src="./assets/images/svg/discord.svg" style="width: 2rem; height: 2rem;"></a>
                    </li>
                    <li class="link_logo">
                        <a href="https://scratch.mit.edu/studios/50812227/curators" target="_blank"><img src="./assets/images/svg/scratch.svg" style="width: 2.5rem; height: 2.5rem;"></a>
                    </li>
                </div>
            </ul>
        </nav>
        <div class=""><img src="./assets/images/png/reimu-network.png" class="logo"></div>
    </header>
    <section v-if="frontmatter.layout === 'home'" class="postslist">
        <a :href="post.url" v-for="post of posts" class="posts">
            <div>
                <h1 style="display:inline;">{{ post.frontmatter.title }}</h1><span> - {{ post.frontmatter.date }}</span>
                <p>{{post.frontmatter.description}}</p>
            </div>
        </a>
    </section>
    <section v-else class="contnair">
        <div class="left"></div>
        <Content class="content" />
        <div class="right"></div>
    </section>
</template>
