<template>
  <div class="flex min-h-screen bg-gray-100">
    <!-- Sidebar -->
    <aside class="w-64 bg-gray-800 text-white flex flex-col">
      <div class="p-4 text-xl font-bold border-b border-gray-700">
        Admin Panel1
      </div>

      <nav class="flex-1 mt-4 space-y-2">
        <button
          v-for="link in links"
          :key="link"
          @click="active = link"
          :class="[
            'w-full text-left px-4 py-2 hover:bg-gray-700 transition',
            active === link ? 'bg-gray-700' : ''
          ]"
        >
          {{ link }}
        </button>
      </nav>

      <div class="p-4 border-t border-gray-700 text-sm text-gray-400">
        © 2025 Admin
      </div>
    </aside>

    <!-- Main content -->
    <main class="flex-1 p-6 overflow-y-auto">
      <h1 class="text-2xl font-semibold mb-6">{{ active }}</h1>

      <!-- Dashboard -->
      <div v-if="active === 'Dashboard'">
        <p class="mb-4">Welcome to your admin dashboard!</p>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
          <div class="p-4 bg-blue-100 text-blue-800 rounded">Users: 124</div>
          <div class="p-4 bg-green-100 text-green-800 rounded">Sales: $3,200</div>
          <div class="p-4 bg-yellow-100 text-yellow-800 rounded">Visitors: 890</div>
        </div>
      </div>

      <!-- Users -->
      <div v-if="active === 'Users'">
        <h2 class="text-xl font-bold mb-4">User List</h2>
        <table class="min-w-full border text-left bg-white">
          <thead class="bg-gray-200">
            <tr>
              <th class="px-4 py-2">Name_page dashbord</th>
              <th class="px-4 py-2">Email</th>
            </tr>
          </thead>
          <tbody>
            <tr
              v-for="user in users"
              :key="user.email"
              class="border-t hover:bg-gray-50"
            >
              <td class="px-4 py-2">{{ user.name }}</td>
              <td class="px-4 py-2">{{ user.email }}</td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- Settings -->
      <div v-if="active === 'Settings'">
        <h2 class="text-xl font-bold mb-4">Settings</h2>
        <form class="space-y-4 max-w-md bg-white p-4 rounded shadow">
          <div>
            <label class="block mb-1 font-medium">Username</label>
            <input
              v-model="settings.username"
              type="text"
              class="w-full border rounded px-3 py-2"
              placeholder="Enter username"
            />
          </div>
          <div>
            <label class="block mb-1 font-medium">Email</label>
            <input
              v-model="settings.email"
              type="email"
              class="w-full border rounded px-3 py-2"
              placeholder="Enter email"
            />
          </div>
          <button
            type="button"
            @click="saveSettings"
            class="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700"
          >
            Save Changes
          </button>
        </form>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const links = ['Dashboard', 'Users', 'Settings']
const active = ref('Dashboard')

const users = ref([
  { name: 'Alice Johnson', email: 'alice@example.com' },
  { name: 'Bob Smith', email: 'bob@example.com' },
  { name: 'Charlie Brown', email: 'charlie@example.com' },
])

const settings = ref({
  username: 'Admin',
  email: 'admin@example.com',
})

function saveSettings() {
  alert(`Saved!\nUsername: ${settings.value.username}\nEmail: ${settings.value.email}`)
}
</script>

<style>
body {
  margin: 0;
  font-family: 'Inter', sans-serif;
}
</style>
