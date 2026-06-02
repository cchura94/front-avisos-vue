<template>
    <div class="container mx-auto px-4 py-8">

        <h1 class="text-3xl font-bold mb-6">
            Avisos Clasificados
        </h1>

        <!-- FORMULARIO -->
        <div class="bg-white p-6 rounded-xl shadow mb-8">
            <h2 class="text-xl font-bold mb-4">
                {{ editando ? 'Editar Publicación' : 'Nueva Publicación' }}
            </h2>

            <form @submit.prevent="guardar">
                <div class="grid md:grid-cols-2 gap-4">

                    <input
                        v-model="form.titulo"
                        type="text"
                        placeholder="Título"
                        class="border rounded-lg p-3"
                        required
                    >

                    <input
                        v-model="form.categoria"
                        type="text"
                        placeholder="Categoría"
                        class="border rounded-lg p-3"
                        required
                    >

                    <input
                        v-model="form.imagen"
                        type="text"
                        placeholder="URL Imagen"
                        class="border rounded-lg p-3 md:col-span-2"
                    >

                    <textarea
                        v-model="form.descripcion"
                        placeholder="Descripción"
                        rows="4"
                        class="border rounded-lg p-3 md:col-span-2"
                        required
                    ></textarea>

                </div>

                <div class="mt-4 flex gap-2">
                    <button
                        type="submit"
                        class="bg-blue-600 text-white px-5 py-2 rounded-lg hover:bg-blue-700"
                    >
                        {{ editando ? 'Actualizar' : 'Guardar' }}
                    </button>

                    <button
                        v-if="editando"
                        type="button"
                        @click="cancelarEdicion"
                        class="bg-gray-500 text-white px-5 py-2 rounded-lg"
                    >
                        Cancelar
                    </button>
                </div>
            </form>
        </div>

        <!-- LISTADO -->
        <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">

            <div
                class="bg-blue-200 rounded-xl shadow-md border border-gray-100"
                v-for="publi in publicaciones"
                :key="publi.id"
            >

                <img
                    :src="publi.imagen"
                    :alt="publi.titulo"
                    class="w-full h-48 object-cover rounded-t-xl"
                    v-if="publi.imagen"
                >

                <div class="p-5">

                    <div class="flex items-center justify-between mb-3">
                        <span
                            class="px-3 py-1 text-xs font-semibold rounded-full bg-blue-100 text-blue-700"
                        >
                            {{ publi.categoria }}
                        </span>
                    </div>

                    <h2 class="text-xl font-semibold text-gray-800 mb-2">
                        {{ publi.titulo }}
                    </h2>

                    <p class="text-gray-600 text-sm mb-4">
                        {{ publi.descripcion }}
                    </p>

                    <div class="flex gap-2">
                        <button
                            @click="editar(publi)"
                            class="bg-yellow-500 text-white px-3 py-2 rounded"
                        >
                            Editar
                        </button>

                        <button
                            @click="eliminar(publi.id)"
                            class="bg-red-600 text-white px-3 py-2 rounded"
                        >
                            Eliminar
                        </button>
                    </div>

                </div>

            </div>

        </div>

    </div>
</template>

<script setup>
import axios from "axios";
import { onMounted, ref } from "vue";

const API_URL = "http://127.0.0.1:8000/api/publicacion";

const publicaciones = ref([]);
const editando = ref(false);
const idEditar = ref(null);

const form = ref({
    titulo: "",
    descripcion: "",
    imagen: "",
    categoria: ""
});

const cargarPublicaciones = async () => {
    try {
        const res = await axios.get(API_URL);
        publicaciones.value = res.data;
    } catch (error) {
        console.error(error);
    }
};

const guardar = async () => {
    try {

        if (editando.value) {

            await axios.put(
                `${API_URL}/${idEditar.value}`,
                form.value
            );

        } else {

            await axios.post(
                API_URL,
                form.value
            );

        }

        limpiarFormulario();
        await cargarPublicaciones();

    } catch (error) {
        console.error(error);
    }
};

const editar = (publi) => {

    editando.value = true;
    idEditar.value = publi.id;

    form.value = {
        titulo: publi.titulo,
        descripcion: publi.descripcion,
        imagen: publi.imagen,
        categoria: publi.categoria
    };
};

const eliminar = async (id) => {

    if (!confirm("¿Desea eliminar esta publicación?")) {
        return;
    }

    try {

        await axios.delete(`${API_URL}/${id}`);

        await cargarPublicaciones();

    } catch (error) {
        console.error(error);
    }
};

const cancelarEdicion = () => {
    limpiarFormulario();
};

const limpiarFormulario = () => {

    editando.value = false;
    idEditar.value = null;

    form.value = {
        titulo: "",
        descripcion: "",
        imagen: "",
        categoria: ""
    };
};

onMounted(() => {
    cargarPublicaciones();
});
</script>