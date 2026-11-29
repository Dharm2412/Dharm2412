# Dharm Patel

I build full-stack apps, automate workflows with AI, and write about how these systems work. If you have a minute, there’s a small puzzle from one of my projects below.

## Inside CollabSpace

CollabSpace gives a team one room to sketch on a whiteboard, edit code together, and ask an AI for help. Here’s the board with a diamond drawn inside a rectangle.

[![CollabSpace whiteboard showing a diamond inside a rectangle, with the room controls on the left and drawing tools on the right](https://github.com/user-attachments/assets/02422095-2119-4047-bcb4-b9768811e6b9)](https://taupe-elf-a3ee2f.netlify.app/)

**You move the diamond. What does your browser send to the room?**

A picture of the board, the path your pointer took, or the change to the drawing?

<details>
<summary><strong>Reveal what travels over the wire</strong></summary>

The change to the drawing. The editor listens for document changes made by the local user and sends them with the room ID in a `whiteboard-draw` event. A second tab in the same room applies the change to its own copy of the board.

That leaves one more puzzle. Why doesn’t the second tab send the edit straight back? The sender listens for changes marked `user`, and the receiver marks incoming edits as remote. You can see both halves in the same component. [Follow the event in Whiteboard.jsx](https://github.com/Dharm2412/CollabSpace/blob/6cf7e30c4639d8a862ce3603521465056c5ef07f/src/components/Whiteboard.jsx#L155-L176)

</details>

[Open CollabSpace](https://taupe-elf-a3ee2f.netlify.app/) · [Browse the source](https://github.com/Dharm2412/CollabSpace)

## Elsewhere on my workbench

| Project | A way in |
| --- | --- |
| **Codiee** | I’m exploring what a self-hosted coding agent could look like. The public repo introduces the idea on a coming-soon page. [Read the project brief](https://github.com/Dharm2412/Codiee#readme) |
| **Prime News** | A news reader that lets you switch between beats like science, business, and entertainment. [Open the reader](https://primenews11.netlify.app/) · [Browse the source](https://github.com/Dharm2412/Prime-News) |

<details>
<summary><strong>What I build with</strong></summary>

- **Apps** · TypeScript, JavaScript, React, Next.js, Node.js
- **Models and automation** · Python, PyTorch, TensorFlow
- **Design and delivery** · Figma, Git, Docker, AWS
- **Other languages I use** · C, Java

</details>

## Send me a good problem

What’s one task you still copy and paste between two apps? Tell me what goes in and what you wish came out. [Send me the workflow](mailto:dharmpatel24123@gmail.com?subject=A%20workflow%20idea)

I’m also interested in AI stories worth testing. If you’ve seen a demo that made you ask “does that actually work?”, [send me the demo and your question](mailto:dharmpatel24123@gmail.com?subject=An%20AI%20story%20tip).
