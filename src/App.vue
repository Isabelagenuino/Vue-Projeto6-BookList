<script setup>
import { ref, reactive } from "vue";
import Books from "./components/Books.vue";
import BookProgress from "./components/BookProgress.vue";
import AddBook from "./components/AddBook.vue";

let books = reactive([
  {
    id: 1,
    title: "Europe: A History",
    cover:
      "https://m.media-amazon.com/images/I/51Vukz33ZNL._AC_UY327_FMwebp_QL65_.jpg",
    isRead: true,
    isbn: "0-395-07157-8",
    author: "Norman Davies",
  },
  {
    id: 2,
    title: "A culpa é das estrelas",
    cover:
      "https://m.media-amazon.com/images/I/51M9IbBqxCL._AC_UY327_FMwebp_QL65_.jpg",
    isRead: false,
    isbn: "0-395-07157-8",
    author: "John Green e Renata Pettengill",
  },
  {
    id: 3,
    title: "Becoming",
    cover:
      "https://m.media-amazon.com/images/I/81yyfjVd1ML._AC_UY327_FMwebp_QL65_.jpg",
    isRead: false,
    isbn: "0-395-07157-8",
    author: "Daniel Trejo",
  },
  {
    id: 4,
    title: "Sonnets",
    cover:
      "https://m.media-amazon.com/images/I/81IEFqowAlL._SL1500_.jpg",
    isRead: false,
    isbn: "0-395-07157-8",
    author: "William Shakespeare",
  },
]);

console.log(Math.max(...books.map(book => book.id)) + 1);

function addBook(newBook){
  console.log('novo livro', newBook)
  newBook.id = Math.max(...books.map(book => book.id)) + 1;
  books.push(newBook);
  showAddBook.value = false;
}

let showAddBook = ref (false);

function toggleIsRead(bookId) {
  books.forEach((book)=> {
    if (book.id === bookId) {
      book.isRead = !book.isRead;
    }
  });
}

</script>

<template>

  <div v-if="!showAddBook" class="container">
    <h1>📖 Meus Livros</h1>
    <div class="header-btns">
      <button 
      class="btn"
      @click ="showAddBook = true">
        Adicionar Livro +
      </button>
    </div>

    <div class="books-container">
      <Books @toggleIsRead="toggleIsRead" :books="books" />

      <BookProgress :books="books" />

    </div>
  </div>
  <div v-else class="container">
    <AddBook @addBook="addBook" @closeAddBook="showAddBook = false" />
  </div>

</template>

<style scoped></style>
