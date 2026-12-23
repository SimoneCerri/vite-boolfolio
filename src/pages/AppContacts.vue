<script>
import AppJumbotron from "../components/AppJumbotron.vue";
import ContactForm from "../components/ContactForm.vue";

export default
    {
        name: 'AppContacts',
        components:
        {
            AppJumbotron,
            ContactForm
        }
    }
</script>

<template>
    <AppJumbotron page-title="CONTACTS" link="home" btn-title="Home" />
    <ContactForm />
</template>

<style></style>