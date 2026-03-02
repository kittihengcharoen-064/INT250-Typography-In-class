<script setup></script>

<script setup></script>

<template>
  <div class="flex justify-center items-center min-h-screen bg-gray-100">
    <div class="bg-white p-2 mx-1 rounded-xl shadow-lg">
      <div class="flex flex-col md:flex-row p-10 rounded-xl">
        <img
          src="/image.png"
          alt=""
          class="flex-1 object-cover border-b-[10px] md:border-b-0 md:border-r-[10px] border-white rounded-xl md:h-64 md:rounded-l-xl md:rounded-r-none transform hover:scale-105 duration-200"
        />

        <div class="m-5">
          <h2 class="font-serif text-xl font-medium text-center md:text-left">
            Get Diet and Fitness Tips in Your Inbox
          </h2>

          <p
            class="my-4 text-xs leading-5 tracking-wide text-center md:text-left"
          >
            Eat better and exercise better. Sign up for the Diet & Fitness
            newsletter.
          </p>

          <div
            class="flex flex-col mt-5 space-y-4 md:space-y-0 md:space-x-3 md:flex-row"
          >
            <input
              type="email"
              placeholder="Enter your email address"
              class="flex-1 px-4 py-3 rounded-xl border border-gray-300 text-center md:text-left placeholder:text-xs placeholder:text-center md:placeholder:text-left focus:outline-none focus:ring-2 focus:ring-lime-500"
            />

            <button
              class="flex-1 rounded-xl bg-lime-500 hover:bg-lime-700 text-zinc-800 hover:text-white duration-200 py-3 text-lg font-medium"
            >
              Subscribe
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped></style>
