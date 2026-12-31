# Gym Motion · 3D exercise database

Search **3,727 exercises** by muscle, equipment or movement. Build a workout screen with a video preview, then match your licensed files by exercise ID.

**[Get 30 free exercises without watermarks](https://gymmotion.com/free-animations/?utm_source=github&utm_medium=referral&utm_campaign=readme#gallery)** · [Browse the full library](https://gymmotion.com/videos/?utm_source=github&utm_medium=referral&utm_campaign=readme) · [Licence](https://gymmotion.com/license/)

| [Deep Push-Up](https://gymmotion.com/videos/28-deep-push-up.html) | [Dumbbell Goblet Squat](https://gymmotion.com/videos/359-dumbbell-goblet-squat.html) | [Kettlebell Swing](https://gymmotion.com/videos/683-kettlebell-swing.html) |
|:---:|:---:|:---:|
| [![Deep push-up](https://gymmotion.com/assets/video-posters/28.webp)](https://gymmotion.com/videos/28-deep-push-up.html) | [![Goblet squat](https://gymmotion.com/assets/video-posters/359.webp)](https://gymmotion.com/videos/359-dumbbell-goblet-squat.html) | [![Kettlebell swing](https://gymmotion.com/assets/video-posters/683.webp)](https://gymmotion.com/videos/683-kettlebell-swing.html) |

## [Try the live explorer](https://gymmotioncloud.github.io/3d-exercise-database/)

Choose **Free** to watch all 30 samples without a watermark. Use **Get free files** to download from Gym Motion. The All, Home and Gym tabs show watermarked previews.

To run it locally, download this repository using **Code → Download ZIP** and extract it. Open [index.html](index.html) in a browser and choose [exercises.json](exercises.json) when prompted. No install or API key. Videos play from Gym Motion and require an internet connection.

- **Gym**: 2,456 exercises. **Home**: 1,271 exercises.
- **Free**: 30 exercises from those collections, not 30 additional records. Try `#359` or `kettlebell`.
- Prefer a spreadsheet? Open [exercises.csv](exercises.csv). For JSON, use the array in [exercises.json](exercises.json).

## Find an exercise in JavaScript

Run this in the repository directory with Node.js:

```js
const exercises = require('./exercises.json');
const squat = exercises.find(exercise => exercise.id === 359);
console.log(squat.name, squat.target, squat.page);
// Dumbbell Goblet Squat · Quadriceps, glutes
```

| Field | Meaning |
| --- | --- |
| `id`, `name` | Numeric Gym Motion ID and exercise name. Use the ID rather than a row number. |
| `collection`, `type` | Gym or home collection and exercise type. |
| `bodyPart`, `target`, `equipment` | Body region, target muscles and equipment as text. |
| `page` | Exercise page on Gym Motion. |
| `preview`, `poster` | Evaluation video and still image. These are not production downloads. |
| `freeSample` | True for exercises included in the free pack. The preview link is still a preview. |

## From preview to production

The [free pack](https://gymmotion.com/free-animations/?utm_source=github&utm_medium=referral&utm_campaign=starter) includes MP4, GIF and transparent PNG files, with JSON and SQLite data. Downloads require an email address and acceptance of the [free animation terms](https://gymmotion.com/free-animations/#free-license). Commercial use is covered by those terms.

For other exercises, [choose a licensed package](https://gymmotion.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=readme). Match your files by ID and point your player to your own licensed media instead of the preview URL.

**Public previews are not an open licence for the media.** Do not remove watermarks, redistribute the raw assets or use preview URLs as a production video feed. No paid originals are stored in this repository.

[Gym Motion](https://gymmotion.com/) · [Licensing questions](mailto:license@gymmotion.com)
