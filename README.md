# SnapInventory

Turn a photograph into a checked inventory list you can download. In this three-hour introductory lab for BS Artificial Intelligence at SEECS, NUST, you wire a pretrained object detector into a Python web app, test your code, and deploy it online.

**[Open the lab handout (`LAB.md`) →](LAB.md)**

Everything runs in your browser with GitHub Codespaces and deploys to Streamlit Community Cloud—no local setup, webcam, API key, or paid plan is required. The pretrained model and sample photos are included.

![SnapInventory detecting office equipment such as chairs, monitors, a keyboard, books, and a potted plant in the main sample photo.](docs/completed-example.png)

---

## Project submission

*Students: complete this section after deploying your app (see Section 7 of `LAB.md`). Answer the three questions in your own words (1–2 lines each) without using AI tools.*

- **Live app:** https://snapinventory-nnb25febzjtjprrcueqsac.streamlit.app/

### Confidence threshold experiment

1. **Using the `Office equipment` sample photo, choose two confidence settings that produce different inventory results. What settings did you choose, and how did the detected objects and their counts change?**
   1. Confidence settings and inventory changes
   I would compare 0.35 and 0.70. At 0.35, more objects are detected, including less-confident predictions, while at 0.70, fewer objects remain because weaker detections are filtered out, reducing the inventory counts.

2. **Which function you implemented controls this behaviour, and how does it decide which detections to keep?**
   2. Function controlling this behaviour
      The function is filter_predictions() in inventory.py. It checks each detection's confidence score and keeps only those whose confidence is greater than or equal to the selected threshold.

3. **In a real warehouse, store, or lab inventory system, what practical problem could happen if this threshold were set too low or too high?**
   3. Practical problem in real life
      If the threshold is too low, incorrect detections may cause overcounting, while a threshold that is too high may miss actual items and cause undercounting, resulting in inaccurate inventory records.
