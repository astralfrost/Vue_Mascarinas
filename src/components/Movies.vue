<template>
    <div>
      <h2>Movie List</h2>
      <ul>
        <li
          v-for="movie in movies"
          :key="movie.title"
          :class="{
            'top-rated': movie.rating >= 8,
            'average-rated': movie.rating < 8
          }"
        >
          {{ movie.title }} -
          <span v-for="n in 10" :key="n" class="pink-star">
            {{ n <= movie.rating ? '★' : '☆' }}
          </span>
        </li>
      </ul>
      <p>Average Rating: {{ averageRating }}</p>
    </div>
  </template>
  
  <script setup>
  import { ref, computed } from "vue";
  
  const movies = ref([
    { title: "The Wrong Turn", rating: 10 },
    { title: "The Bots", rating: 7 },
    { title: "Maggie", rating: 9 },
    { title: "Jurasic GAG", rating: 10 },
    { title: "The Amigo Bayts", rating: 7 },
    { title: "Walking Dead", rating: 9 }
  ]);
  
  const averageRating = computed(() => {
    let sum = movies.value.reduce((acc, m) => acc + m.rating, 0);
    return (sum / movies.value.length).toFixed(1);
  });
  </script>
  
  <style scoped>
  .top-rated {
    color: gold;
    font-weight: bold;
  }
  
  .average-rated {
    color: gray;
  }
  
  .star {
    color: gold;
    font-size: 5em;
  }
  </style>