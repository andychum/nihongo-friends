# Japanese Reading Bookshelf · ちいさな よみもの

Ten illustrated beginner Japanese stories by Andy Chum for children learning in one-to-one online lessons.

**[Open the private reading bookshelf](https://andy-kutsushita-ehon.awakeazure4.chatgpt.site)** · Teacher access requires the authorised ChatGPT account. In a live lesson, the teacher can share the browser window and computer sound.

## Inside the bookshelf

Each story has six pages, with a short kana reading, an illustration, Japanese narration at two speeds, and a speaking question. Children can listen on the first reading and retell the story from the pictures on the next.

| Story | Language focus |
| --- | --- |
| くつしたは どこ？ | Locations and describing where something is |
| あめの ひ | Weather, colours and clothing |
| バスに のって | Transport and destinations |
| どうぶつの かくれんぼ | Animals and guessing from clues |
| おみせやさん ごっこ | Requests with ～を ください |
| あさの おと | Recognising and imitating everyday sounds |
| ちいさな たね | Describing how a plant grows |
| ロボットを かこう | Shapes, body parts and counting |
| うみで みつけたよ | Describing seaside discoveries |
| だれの おとしもの？ | Asking who something belongs to |

## Reader code

[View the HTML reader](./reader.html). The reader includes page navigation, audio playback, slower listening, text hiding and question reveal. The complete illustrated and narrated lessons are on the private bookshelf linked above.

To use the reader with your own material, place `story.js` alongside `reader.html`. Each entry contains the reading, an image description, and a speaking prompt.

```js
window.storyPages = [
  ["まるい つきが みえるよ。", "夜空に満月が見えます。", "つきは どんな かたち？"]
];
```

Add one illustration and one audio clip per page. Name the first pair `p0.webp` and `a0.mp3`, the second pair `p1.webp` and `a1.mp3`, and so on. Open `reader.html` in a browser to start.

[Lessons with Andy](https://www.andychumenglishjapanese.com/) · [Instagram @andyteachesenglish](https://www.instagram.com/andyteachesenglish/)
