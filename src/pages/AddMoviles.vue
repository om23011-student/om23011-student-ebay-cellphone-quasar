<template>
  <q-page class="q-pa-md flex flex-center">
    <q-card flat bordered style="width: 100%; max-width: 560px">
      <q-card-section>
        <div class="text-h6 text-weight-bold">
          Carga masiva de móviles de prueba
        </div>
        <div class="text-caption text-grey-7 q-mt-xs">
          Se subirán <strong>{{ movilesPrecargados.length }} dispositivos</strong> a Firestore
          y la imagen seleccionada se adjuntará a cada uno en CouchDB (<code>/fpi-imagenes</code>).
        </div>
      </q-card-section>

      <q-separator />

      <q-form @submit.prevent="subirTodo">
        <q-card-section class="q-gutter-md">
          <q-file
            v-model="imagenGenerica"
            label="Seleccionar imagen genérica (ej. default-phone.jpg)"
            outlined
            accept="image/*"
            :disable="subiendo"
          >
            <template #prepend>
              <q-icon name="image" />
            </template>
            <template v-if="imagenGenerica" #append>
              <q-icon
                name="close"
                class="cursor-pointer"
                @click.stop.prevent="imagenGenerica = null"
              />
            </template>
          </q-file>

          <div v-if="subiendo || completados > 0" class="q-mt-md">
            <div class="row justify-between text-caption q-mb-xs">
              <span>Progreso de carga</span>
              <span>{{ completados }} / {{ movilesPrecargados.length }}</span>
            </div>
            <q-linear-progress
              :value="progreso"
              color="primary"
              size="10px"
              rounded
            />
          </div>

          <q-banner
            v-if="erroresCouch > 0"
            dense
            rounded
            class="bg-amber-1 text-amber-10 text-caption"
          >
            Se subieron los productos a Firestore, pero {{ erroresCouch }} imágenes no se pudieron subir a CouchDB (verifica que CouchDB esté encendido en <code>localhost:5984</code>).
          </q-banner>
        </q-card-section>

        <q-card-actions align="right" class="q-px-md q-pb-md">
          <q-btn
            flat
            label="Volver al feed"
            no-caps
            :disable="subiendo"
            @click="router.push('/')"
          />
          <q-btn
            type="submit"
            color="primary"
            icon="cloud_upload"
            label="Submit (Subir todo)"
            no-caps
            unelevated
            :loading="subiendo"
            :disable="!imagenGenerica"
          />
        </q-card-actions>
      </q-form>
    </q-card>
  </q-page>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'
import { useQuasar } from 'quasar'

import { db } from '@/boot/firebase'
import { collection, addDoc } from 'firebase/firestore'
import { api } from '@/boot/axios'

import movilesPrecargados from '@/pages/movilesSotock.json'

const $q = useQuasar()
const router = useRouter()

const imagenGenerica = ref(null)
const subiendo = ref(false)
const completados = ref(0)
const erroresCouch = ref(0)

const progreso = computed(() => {
  if (movilesPrecargados.length === 0) return 0
  return completados.value / movilesPrecargados.length
})

async function subirImagenUnicaCouchDB(idDocumento, file) {
  const extension = file.name.split('.').pop() || 'jpg'
  const attname = `archivo0.${extension}`
  const endpoint = `/fpi-imagenes/${encodeURIComponent(idDocumento)}/${encodeURIComponent(attname)}`

  await api.put(endpoint, file, {
    headers: {
      'Content-Type': file.type || 'image/jpeg'
    }
  })
}

async function subirTodo() {
  if (!imagenGenerica.value) {
    $q.notify({
      type: 'warning',
      message: 'Selecciona primero la imagen genérica.',
      position: 'top-right'
    })
    return
  }

  subiendo.value = true
  completados.value = 0
  erroresCouch.value = 0

  try {
    for (const item of movilesPrecargados) {
      const nuevoProducto = {
        Sistema: String(item.Sistema),
        descripcion: String(item.descripcion),
        estado: String(item.estado),
        marca: String(item.marca),
        modelo: String(item.modelo),
        pantalla: Number(item.pantalla),
        precio: parseInt(item.precio, 10),
        ram: String(item.ram),
        rom: String(item.rom),
        telefono: String(item.telefono),
        titulo: String(item.titulo),
        vendedor: String(item.vendedor)
      }

      // 1. Crear documento en Firestore
      const docRef = await addDoc(collection(db, 'product'), nuevoProducto)

      // 2. Adjuntar imagen en CouchDB usando el mismo ID
      try {
        await subirImagenUnicaCouchDB(docRef.id, imagenGenerica.value)
      } catch (errCouch) {
        erroresCouch.value++
        console.warn(`No se pudo adjuntar imagen para ${docRef.id}:`, errCouch.message)
      }

      completados.value++
    }

    $q.notify({
      type: 'positive',
      icon: 'check_circle',
      message: `Se cargaron ${completados.value} móviles correctamente.`,
      position: 'top-right',
      timeout: 3000
    })
  } catch (error) {
    console.error('Error en la carga masiva:', error)
    $q.notify({
      type: 'negative',
      message: 'Ocurrió un error al subir los dispositivos a Firestore.',
      position: 'top-right'
    })
  } finally {
    subiendo.value = false
  }
}
</script>