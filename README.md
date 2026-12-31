<img src="https://gymmotion.com/assets/gym-motion-blue-black.webp" alt="Gym Motion" width="184">

# 3D exercise database for fitness apps

Explore **3,727 gym and home exercises** by muscle, equipment or name. See the same movement as a video, a looping GIF, a start-to-finish illustration and a biomechanical breakdown. Try the muscle map and colour controls in your browser, then use the JSON or CSV catalogue to build your own exercise picker.

**[Open interactive showcase](https://gymmotioncloud.github.io/3d-exercise-database/)** · [Search exercises](https://gymmotioncloud.github.io/3d-exercise-database/#explorer) · [Get 30 free samples](https://gymmotion.com/free-animations/?utm_source=github&utm_medium=referral&utm_campaign=readme#gallery)

## One movement, four formats

Compare the seated hammer curl in four views. Choose a format for the screen you are building.

| [Video · MP4](https://gymmotion.com/videos/) | [Biomechanical analysis](https://gymmotion.com/biomechanical-analysis/) |
|:--|:--|
| [![Hammer curl video](https://gymmotion.com/assets/formats/268-hammer-curl-mp4.webp)](https://gymmotioncloud.github.io/3d-exercise-database/#formats) | [![Annotated hammer curl](https://gymmotion.com/assets/formats/268-hammer-curl-biomechanical.webp)](https://gymmotioncloud.github.io/3d-exercise-database/#formats) |
| Show grip, tempo and the full repetition in a workout player. | Explain movement phases and estimated joint angles in a coaching view. |
| **[Animated GIF](https://gymmotion.com/animated-gifs/)** | **[Illustration · PNG](https://gymmotion.com/illustrations/)** |
| <img src="https://gymmotion.com/assets/formats/268-hammer-curl.gif" width="200" alt="Hammer curl on repeat"> | ![Start and finish positions](https://gymmotion.com/assets/formats/268-hammer-curl-illustration-optimized.webp) |
| Preview the movement on repeat in a compact exercise list. | Put the start and finish side by side in a plan, card or printable PDF. |

## Interactive tools

| [Live Muscle Heatmap](https://gymmotioncloud.github.io/3d-exercise-database/#heatmap) | [Custom muscle colours](https://gymmotioncloud.github.io/3d-exercise-database/#custom) |
|:--|:--|
| <img src="https://gymmotion.com/assets/live-heatmap/front-review.webp" width="99" alt="Front anatomy"> <img src="https://gymmotion.com/assets/live-heatmap/back-review.webp" width="99" alt="Back anatomy"> | ![Cable hanging knee raise with blue highlights](https://gymmotion.com/assets/custom-highlights/cable-hanging-knee-raise-blue.webp) |
| Select multiple muscle groups, then flip the model. Use the [full heatmap](https://gymmotion.com/#live-heatmap) to export a PNG. | Pick a colour to see how the moving highlight looks against a neutral athlete. [Explore customisation](https://gymmotion.com/custom-animations/#muscle-highlight-preview). |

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
