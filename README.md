# 🖼️➡️📄 Image-to-PDF Script (Google Drive Blob Images)

A simple, optimized **bookmarklet-style script** that grabs **blob-based images** (like those from Google Drive preview), stitches them together, and exports them into a **PDF file** — all directly in your browser. ✨

## 🌟 Features

- ✅ Automatically finds **Google Drive blob images** (`blob:https://drive.google.com/...`)
- ✅ Preserves **page orientation** (portrait / landscape)
- ✅ Smart **image scaling** (prevents huge PDF sizes)
- ✅ Clean **title detection** (falls back to `document.pdf` if not found)
- ✅ Uses **locked jsPDF version** for stability
- ✅ Includes **error handling** (bad image won't break the process)

## 📖 How to Use

1. **Open your Google Drive file preview** (where images are being shown)
2. **Open Developer Tools** (press `F12` or `Ctrl + Shift + I`)
3. Go to the **Console tab**
4. **Paste the script** into the console and hit **Enter**
5. The script will:
   - Scan the page for valid images  
   - Generate a PDF  
   - Automatically download it with the document's title 🎉

## 🛠️ Script

```javascript
// Paste this in browser console
(function () {
  console.log("Loading script ...");

  let script = document.createElement("script");
  script.onload = async function () {
    try {
      const { jsPDF } = window.jspdf;

      let imgElements = document.getElementsByTagName("img");
      let validImgs = [];

      console.log("Scanning content ...");
      for (let i = 0; i < imgElements.length; i++) {
        let img = imgElements[i];
        let checkURLString = "blob:https://drive.google.com/";
        if (!img.src.startsWith(checkURLString)) continue;
        validImgs.push(img);
      }

      console.log(`${validImgs.length} content found!`);
      if (validImgs.length === 0) {
        console.warn("No valid images found. Aborting.");
        return;
      }

      console.log("Generating PDF file ...");
      let pdf = null;

      for (let i = 0; i < validImgs.length; i++) {
        let img = validImgs[i];
        let canvasElement = document.createElement("canvas");
        let con = canvasElement.getContext("2d");
        canvasElement.width = img.naturalWidth;
        canvasElement.height = img.naturalHeight;
        con.drawImage(img, 0, 0, img.naturalWidth, img.naturalHeight);
        let imgData = canvasElement.toDataURL("image/png");

        let orientation = img.naturalWidth > img.naturalHeight ? "l" : "p";

        const maxWidth = 1200; 
        const scale = Math.min(1, maxWidth / img.naturalWidth);
        const pageWidth = img.naturalWidth * scale;
        const pageHeight = img.naturalHeight * scale;

        if (i === 0) {
          pdf = new jsPDF({
            orientation,
            unit: "px",
            format: [pageWidth, pageHeight],
          });
        } else {
          pdf.addPage([pageWidth, pageHeight], orientation);
        }

        try {
          pdf.addImage(imgData, "PNG", 0, 0, pageWidth, pageHeight, "", "SLOW");
        } catch (err) {
          console.error(`Failed to add image ${i}:`, err);
        }

        const percentages = Math.floor(((i + 1) / validImgs.length) * 100);
        console.log(`Processing content ${percentages}%`);
      }

      let titleMeta = document.querySelector('meta[itemprop="name"]');
      let title = titleMeta ? titleMeta.content : "document";
      if (!title.toLowerCase().endsWith(".pdf")) title += ".pdf";

      console.log("Downloading PDF file ...");
      await pdf.save(title, { returnPromise: true });
      console.log("PDF downloaded!");
    } catch (err) {
      console.error("Unexpected error:", err);
    } finally {
      document.body.removeChild(script);
    }
  };

  let scriptURL = "https://unpkg.com/jspdf@2.5.1/dist/jspdf.umd.min.js";
  let trustedURL;
  if (window.trustedTypes && trustedTypes.createPolicy) {
    const policy = trustedTypes.createPolicy("myPolicy", {
      createScriptURL: (input) => input,
    });
    trustedURL = policy.createScriptURL(scriptURL);
  } else {
    trustedURL = scriptURL;
  }

  script.src = trustedURL;
  document.body.appendChild(script);
})();
```

## ⚠️ Important Notes

- This script works specifically with Google Drive blob images
- Make sure you have permission to download the content
- The script runs entirely in your browser - no data is sent to external servers
- Large documents may take a few moments to process

## 🔧 Troubleshooting

**No images found?**
- Make sure you're on a Google Drive preview page with visible images
- Check that the images have loaded completely before running the script

**PDF not downloading?**
- Check your browser's download settings
- Ensure pop-ups and downloads are allowed for the current site

**Script errors?**
- Try refreshing the page and running the script again
- Check the browser console for detailed error messages
