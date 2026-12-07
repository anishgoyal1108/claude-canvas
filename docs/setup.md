# Setup

1. Install the Excalidraw plugin in Obsidian. Copy the files in `plugin/` to `<vault>/.obsidian/plugins/claude-bridge/` and enable **Claude Canvas**. The plugin ID is `claude-bridge` for compatibility with existing installs and toolbar scripts.
2. Start [Claude Bridge](https://github.com/anishgoyal1108/claude-bridge) on the machine that runs the model. Set **Bridge URL** in Claude Canvas settings. The local default is `http://127.0.0.1:8765`. For iPad, use a private, authenticated connection to that machine.
3. Open a drawing and run **Live check what is on screen**, **Good question about what is on screen**, or **Ask about this drawing** from the command palette. For Excalidraw toolbar buttons, copy `excalidraw/` into the configured Excalidraw scripts folder and pin the two scripts.

The screenshots show the review panels before a request, on a real ray optics drawing.

## What each tool sends

Live Check exports the selected scope as an image, collects existing canvas text and LaTeX, and can include the note embedding the drawing. It asks the model for substantial maths or reasoning issues and highlights where a reported issue appears. Good Question uses the drawing and any available parent note to suggest two questions about an assumption, method, or implication. Ask about this drawing supports a follow-up conversation.

The [ExcaliMath handwriting tools](https://github.com/anishgoyal1108/excalidraw-catppuccin-math) can convert ink to LaTeX via Pix2Text or SimpleTex. Live Check itself currently sends the canvas image and metadata. It does not require a separate OCR service.

## Connect another backend

The reference service uses Claude Code. A different backend needs an adapter for the bridge protocol. The client expects `GET /health`, `GET /token` returning a token, bearer-authenticated `POST /query` for image and prompt requests, `POST /query/stream` for the Ask conversation, and `DELETE /session/<id>` for cleanup. The plugin's `Bridge` class defines the request and response shapes. The endpoint must accept the Obsidian client origin and preserve the model's structured results for both review panels.
