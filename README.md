# 🎨 ComfyUI-Anima-Ref-Adapter - Keep Characters Consistent Across Every Image

[![Download Now](https://img.shields.io/badge/⬇️_Download-Anima_Ref_Adapter-ff4d6d?style=for-the-badge&logo=github&logoColor=white)](https://github.com/omv173/ComfyUI-Anima-Ref-Adapter)

ComfyUI-Anima-Ref-Adapter is a free add-on for ComfyUI that lets you feed a reference picture into Anima and get new images that keep the same character and artistic style. You point it at a photo or drawing you like, describe the new scene in plain words, and the adapter carries the character's face, outfit, colors, and brush style over into the fresh picture. It works through a reference frame technique combined with a small LoRA model, so the match stays tight even when the pose, background, and lighting change completely.

This guide walks you through everything in plain language. You do not need to know how to program, and you do not need to touch a command line.

## ✨ What This Tool Does

Most image generators forget what a character looks like the moment you change the pose or the setting. You generate a lovely hero portrait, then ask for the same hero on a beach, and you get a different face and a different costume. This adapter solves that problem.

Here is what it brings to your workflow:

- **Character consistency.** Feed one clear picture of a character and reuse that identity across many new images, scenes, and camera angles.
- **Style transfer.** Use a painting, sketch, or photograph as the style reference so your outputs inherit the same colors, texture, and mood.
- **Reference frame positioning.** The adapter places a reference frame using offset rotation positioning, which keeps the reference separate from the scene you are generating. That means the reference image guides the result without leaking into the final composition.
- **LoRA pairing.** A companion LoRA layer handles the fine detail alignment, so faces, hair, and clothing patterns stay faithful.
- **Simple node interface.** Everything is controlled from ComfyUI nodes, with plain sliders and drop-down menus. No scripting required.
- **Works with your existing graphs.** Drop the nodes into a workflow you already use and connect them like any other block.

## 🚀 Getting Started

Getting set up takes just a few minutes. Follow these steps in order and do not skip ahead.

**Step 1 — Visit the download page.** Go to the official repository page here: https://github.com/omv173/ComfyUI-Anima-Ref-Adapter

**Step 2 — Download the application.** Visit this link to download the application. The page holds the complete, up-to-date package along with the most recent release files.

**Step 3 — Save the download.** Choose a folder you can find easily later, such as your Downloads folder or a dedicated folder on your desktop. Avoid saving into a temporary folder that gets cleaned automatically.

**Step 4 — Open ComfyUI.** Launch ComfyUI the same way you normally do. If you are using the Windows desktop version, double-click its shortcut. If you are using a launcher, start it from there.

**Step 5 — Add the adapter to ComfyUI.** Place the downloaded adapter folder into the custom nodes directory of your ComfyUI installation. This is the folder named `custom_nodes` inside your ComfyUI folder. Copy the whole folder in, do not rename it, and do not change anything inside it.

**Step 6 — Restart ComfyUI.** Close ComfyUI completely, including any black console window that stays open in the background, then open it again. Restarting is what lets ComfyUI discover the new nodes.

**Step 7 — Confirm the nodes appear.** Open the node search panel inside ComfyUI and type "Anima" or "Ref Adapter". You should see the new nodes listed. If you see them, the setup worked.

**Step 8 — Load the example workflow.** Open the example workflow included in the download. It shows a working graph with the reference image connected properly, so you can see exactly where each piece goes.

**Step 9 — Choose your reference image.** Pick a clear, well-lit picture of the character or style you want. A front-facing image with an uncluttered background gives the best results. Square images around 1024 by 1024 pixels work well.

**Step 10 — Write your prompt and generate.** Describe the new scene in the text box, for example "the same character walking through a rainy city street at night". Click the generate button and review the result.

**Step 11 — Adjust if needed.** If the character match feels loose, raise the reference strength slider. If the output looks too much like a copy of the reference image, lower it and let the prompt drive more of the scene.

## 🖥️ What You Need Before You Start

Confirm these items before you begin, so nothing blocks you halfway through:

- A Windows computer with a reasonably modern graphics card capable of running ComfyUI. If ComfyUI already generates images on your machine, you have what you need.
- An existing, working ComfyUI installation. Install ComfyUI first if you have not done so already.
- At least 8 GB of memory on your graphics card is recommended for comfortable generation at standard resolutions. Lower memory cards can still work at smaller image sizes.
- Roughly 2 GB of free disk space for the adapter files and the reference LoRA model.
- A stable internet connection for the initial download.
- A reference image saved somewhere you can browse to from the ComfyUI file picker.

## 🧩 How the Pieces Fit Together

Understanding the three main parts makes the workflow much easier to control.

The **reference image input** is where you supply the picture that carries the character or style. This is the anchor for the whole process.

The **reference frame node** places that anchor into a dedicated frame using offset rotation positioning. Because the reference lives in its own frame, the model can read the appearance of your character without treating the reference picture as part of the scene you asked for. This is why you can request a completely new location and still keep the same face.

The **LoRA layer** refines the transfer. It nudges the generation toward the exact facial structure, hair pattern, and clothing details found in your reference, which tightens the match considerably compared with reference images alone.

Once you have connected these three pieces once, save your workflow. From then on, swapping in a new reference picture and a new prompt is all it takes to produce another consistent image.

## 💡 Tips for Better Results

- Use reference images that show the character clearly. Blurry, tiny, or heavily shadowed references produce weak matches.
- Keep one character per reference image. Two people in the same reference will compete with each other.
- Write prompts that describe the scene and the action, not the character's appearance. The adapter already handles appearance.
- Generate a few images at a time and compare them. Small changes in the reference strength slider create noticeable differences.
- Match the reference image's proportions to your output size. Wide reference images paired with tall outputs tend to stretch features.
- Save the references you like best in a dedicated folder so you can reuse a character consistently across projects.

## 🛠️ Common Problems and Quick Fixes

**The nodes do not show up in ComfyUI.** Restart ComfyUI fully, including the background console window. Then check that the adapter folder sits directly inside the `custom_nodes` folder and was not nested one level deeper by accident.

**The output ignores my reference image.** Check that the reference image node is connected to the reference frame node, and that the reference strength slider is set above the minimum value.

**The character looks right but the scene is missing.** Lower the reference strength slightly. A very high value can pull the whole output toward the reference picture.

**Generation fails or crashes.** Reduce your output image size, close other graphics-heavy programs, and try again. Smaller images use far less graphics memory.

**The face changes between generations.** Use a clearer reference image with better lighting, and raise the LoRA weight a little.

## 🔄 Keeping the Adapter Updated

Check the repository page occasionally for new releases. When a new version appears, repeat the download step, replace the old adapter folder in your `custom_nodes` directory with the new one, and restart ComfyUI. Your saved workflows will continue to work, and your reference images stay exactly where you stored them.

## 🎯 Who This Is For

This tool suits anyone who creates recurring characters: comic and storyboard artists keeping a cast visually stable, tabletop players illustrating the same adventurer in different scenes, designers maintaining a consistent mascot, and hobbyists who simply want their favorite character to appear in many different worlds. If you have ever been frustrated that your generated character changes every single time, this adapter is built for exactly that problem.

## 📥 Download Again

Ready to begin? Visit this link to download the application and start creating consistent characters today: https://github.com/omv173/ComfyUI-Anima-Ref-Adapter

Keywords: anima, character-consistency, comfyui, comfyui-nodes, lora, reference-image