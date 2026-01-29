# JDH Article Submission Instructions

## 1. Access the JDH JupyterLab Environment

**URL**: http://localhost:8889

**Token** (paste as password if prompted):
```
17981e7f3fd0580dbcec3320362fc0a877ac14d4bb370323
```

**Full URL with token**:
```
http://localhost:8889/lab?token=17981e7f3fd0580dbcec3320362fc0a877ac14d4bb370323
```

### If Docker Isn't Running:
1. Open Docker Desktop app
2. Wait for it to start completely
3. Run in Terminal:
   ```bash
   cd "/Users/nabeel/Dropbox/Spring 2026/Journal of Digital History/jdh-docker"
   docker-compose up -d
   ```
4. Get the new token:
   ```bash
   docker logs jdh-docker-jupyter-1 2>&1 | grep "token="
   ```

---

## 2. Connect Your Zotero Library

1. In JupyterLab, go to **Settings → Settings Editor**
2. Find **Citation Manager** in the left panel
3. Under "Connector for Zotero", click **Connect**
4. Log into your Zotero web account when prompted
5. Click **Authorize** to grant access

---

## 3. Working with Citations

### Insert a New Citation
1. Open your notebook in JupyterLab
2. Click inside a Markdown cell where you want a citation
3. Press **Alt+C** (or click the citation icon in toolbar)
4. Search your Zotero library
5. Select the reference and press Enter to insert

### Insert Bibliography
1. Go to the end of your References section
2. Press **Alt+B** to insert a bibliography cell
3. All cited works will appear automatically

---

## 4. Updating Citations That Are Already Included

The Citation Manager stores citation data in the notebook's metadata. Here's how to update:

### To Edit a Citation's Text Display:
1. Click on the citation in the Markdown cell
2. The citation text will highlight
3. Use the Citation Manager panel to modify how it displays

### To Remove a Citation:
1. Select the citation in the Markdown cell
2. Delete it like regular text
3. The bibliography will auto-update when you refresh

### To Change a Citation to a Different Source:
1. Delete the old citation
2. Press **Alt+C** to insert the new one
3. Bibliography updates automatically

### If Citation Manager Loses Zotero Connection:
1. Go to **Settings → Citation Manager**
2. Click **Disconnect** then **Connect** again
3. Re-authorize with your Zotero account

### To Update Metadata (e.g., page numbers, edition):
1. Update the item in your Zotero library first
2. In JupyterLab, refresh the Citation Manager cache:
   - Settings → Citation Manager → Refresh Library
3. Re-insert the citation if needed

---

## 5. Before Submission

### Run Preflight Check
JDH has an automated preflight check. To use it:

1. Push your notebook to a GitHub repository
2. Add the `.github/workflows/github-actions-preflight.yml` file from:
   https://github.com/C2DH/template_repo_JDH
3. Go to your repo's Actions tab
4. Run the "Preflight" workflow manually
5. Check the generated `report.md` for issues

### Required Cell Tags
Make sure your notebook has these tagged cells:
- `title` - The article title
- `contributor` - Author information
- `abstract` - Article abstract
- `keywords` - Comma-separated keywords
- `hermeneutics` - Methodological reflection cells
- `figure-X` - For figure cells

---

## 6. Stopping Docker

When you're done working:
```bash
cd "/Users/nabeel/Dropbox/Spring 2026/Journal of Digital History/jdh-docker"
docker-compose down
```

---

## 7. File Locations

**Your notebook**: 
`/Users/nabeel/Dropbox/Spring 2026/Journal of Digital History/jdh-docker/work/captioning-the-capital.ipynb`

**Data files**:
`/Users/nabeel/Dropbox/Spring 2026/Journal of Digital History/jdh-docker/work/scripts/results/`

**Original submission folder**:
`/Users/nabeel/Dropbox/Spring 2026/Journal of Digital History/submission/`

---

## Troubleshooting

### "Cannot connect to Docker daemon"
→ Open Docker Desktop and wait for it to fully start

### Token doesn't work
→ Get a fresh token: `docker logs jdh-docker-jupyter-1 2>&1 | grep "token="`

### Citation Manager extension not visible
→ In JupyterLab, click Extensions icon (puzzle piece) on left sidebar
→ Enable "jupyterlab-citation-manager" if disabled

### Bibliography not updating
→ Click in the bibliography cell and press Shift+Enter to refresh it

---

*Generated: January 26, 2026*
