<script lang="ts" setup>
import { ref } from "vue";
import { invoke } from "@tauri-apps/api/core";

interface World {
    host: string;
    port: string;
}

interface Character {
    name?: string;
    password?: string;
}

interface Remember {
    remember: boolean;
    saveas?: string;
}

const login = ref<World & Character & Remember>({
    host: "",
    port: "",
    remember: false,
});
</script>
<template>
    <form class="login" @submit.prevent="">
        <fieldset>
            <legend>World</legend>
            <label>
                <span class="description">Host</span>
                <input type="text" id="world-host" placeholder="example.com" v-model="login.host">
            </label>
            <label>
                <span class="description">Port</span>
                <input type="text" id="world-port" placeholder="0000" v-model="login.port">
            </label>
        </fieldset>
        <fieldset>
            <legend>
                Character
            </legend>
            <label>
                <span class="description">Name</span>
                <input type="text" id="character-name" placeholder="John_Doe" v-model="login.name">
            </label>
            <label>
                <span class="description">Password</span>
                <input type="password" id="character-password" placeholder="********" v-model="login.password">
            </label>
        </fieldset>
        <fieldset>
            <legend>
                Remember me?
            </legend>
            <label for="remember-bool" class="checkbox">
                <input type="checkbox" id="remember-bool" placeholder="example.com" v-model="login.remember">
                <span>Yes</span>
            </label>
            <label :class="{ 'disabled': !login.remember }">
                <span class="description">Save as</span>
                <input :disabled="!login.remember" type="text" id="remember-as" placeholder="Profile name"
                    v-model="login.saveas">
            </label>
        </fieldset>
        <input type="submit" value="Connect">
    </form>
</template>