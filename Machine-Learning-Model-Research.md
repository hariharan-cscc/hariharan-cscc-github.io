# Teachable Machine: Weather Image Classifier

*GitHub Learning Portfolio entry: building a machine learning model without writing code*

**Live model:** [Weather Image Classifier on Teachable Machine](https://teachablemachine.withgoogle.com/models/h9uEqm3g2/)

---

## a. How Teachable Machine Uses Machine Learning to Solve an Arbitrary Problem

[Teachable Machine](https://teachablemachine.withgoogle.com/) is a free, browser-based tool from Google that lets anyone train a machine learning model by showing it examples instead of writing code. It supports three kinds of projects: images, sounds, and body poses. Because the user defines the categories and supplies the examples, the same tool can be pointed at almost any classification problem, such as weather types, plant diseases, hand gestures, or defective parts on an assembly line.

Behind the scenes, Teachable Machine uses **supervised learning** and **transfer learning**. The process has four steps:

1. **Gather examples.** The user creates classes (labels) and uploads images or captures them from a webcam for each one. Each image is resized to 224 × 224 pixels.
2. **Reuse a pre-trained model.** Teachable Machine starts with **MobileNet**, a lightweight convolutional neural network (CNN) that Google already trained on millions of everyday photos. MobileNet already knows how to detect general visual features such as edges, colors, textures, and shapes. Teachable Machine removes MobileNet's final layer and uses the rest as a *feature extractor* that turns each image into a list of numbers.
3. **Train a small new layer.** Only a small classification "head" is trained on the user's examples: a dense layer followed by a softmax layer that outputs one probability per class. Because the heavy lifting was already done by MobileNet, training takes seconds to minutes in the browser and works with only a few dozen images per class. Users can adjust **epochs** (passes through the data), **batch size**, and **learning rate** in the advanced settings.
4. **Predict and export.** The trained model gives a confidence score for each class on new images. It can be shared as a public link or exported to **TensorFlow.js** (web), **TensorFlow Lite** (mobile and edge devices), or **Keras/TensorFlow** (Python).

This approach is what makes Teachable Machine work for *arbitrary* problems: the general visual knowledge is reused, and only the final decision layer is customized for each new problem. See the [Teachable Machine source on GitHub](https://github.com/googlecreativelab/teachablemachine-community) and this [overview of its image classification architecture](https://deepwiki.com/googlecreativelab/teachablemachine-community/7.1-image-classification-architecture) for details.

## b. What Application Did I Create?

I created a **Weather Image Classifier**, an image model that looks at a photo of the sky or landscape and identifies the weather condition it shows. The model recognizes **8 classes**:

| Class | What it represents |
|---|---|
| Sunrise | Clear sky at sunrise, typically orange and yellow tones |
| Sandstorm | Dust or sand filling the air, with low visibility and brown haze |
| Rime | White ice crystals frozen onto trees, plants, or surfaces |
| Rainy | Falling rain, wet surfaces, and dark skies |
| Rainbow | A visible rainbow arc, usually after rain |
| Lightning | Lightning bolts in a stormy sky |
| Foggy | Thick fog or mist that reduces visibility |
| Cloudy | Overcast or cloud-covered sky |

The model was built with Teachable Machine's **Image Project (standard image model)** and saved to the cloud, so it runs directly in a web browser. Users can upload a photo or use a webcam, and the model shows a confidence percentage for each of the 8 classes.

## c. What Problem Is It Intended to Solve?

Weather is usually measured with instruments such as thermometers, rain gauges, and radar, but cameras are everywhere: on phones, traffic poles, airports, farms, and security systems. Most of that footage is never analyzed for weather because a person would have to watch it. This application addresses that gap by **automatically recognizing weather conditions from images**. Some practical uses:

* **Insurance claims:** check photos submitted with property or auto claims against reported conditions such as hail, lightning, or storms.
* **Road and traffic safety:** detect fog, rain, or rime (ice) from roadside cameras and trigger driver warnings.
* **Aviation and airports:** flag low-visibility conditions such as fog or sandstorms from runway cameras to support ground operations.
* **Agriculture:** alert farmers to frost and rime that can damage crops.
* **Photo organization:** auto-tag large photo collections by weather type.

The model does not replace official weather data. It acts as an extra, low-cost sensor that turns ordinary images into useful weather information.

## d. Why Did I Choose to Create This Application?

I chose weather classification for both professional and personal reasons:

* **Professional connection (insurance):** I work at Nationwide, where weather drives a large share of property and auto claims. Storms, hail, lightning, and ice cause significant losses every year. A model that can recognize weather from photos shows how image-based ML could help verify claims, detect fraud, and speed up catastrophe response.
* **Connection to my coursework:** In earlier assignments I researched how ML is used in [weather forecasting](https://arxiv.org/html/2212.12794v2) (Google DeepMind's GraphCast), [insurance claims and fraud detection](https://www.sganalytics.com/blog/ai-insurance-underwriting-claims-fraud/), and [airline operations](https://www.youtube.com/watch?v=g-EkcKp1WxA). Building my own weather classifier let me move from reading about these systems to creating one.
* **Connection to my capstone and data work:** My data analytics capstone compares Franklin County property assessments with Zillow home values. Weather and natural hazards are key factors in property risk and value, so this project complements that work.
* **Learning value:** Weather classes are visually distinct (lightning versus rainbow) but also include harder pairs (foggy versus cloudy, rime versus frost-covered scenes). That makes it a good test of what a CNN can and cannot tell apart.

## e. URL to My Application

* **Teachable Machine model (shareable link):** <https://teachablemachine.withgoogle.com/models/h9uEqm3g2/>
* **Model files (TensorFlow.js):** `model.json`, `metadata.json`, and `weights.bin` are hosted at the same URL. The model uses Teachable Machine image package version 0.8.4 with 224 × 224 pixel input images.

### Using the Model in a Web Page

Because the model is exported to TensorFlow.js, it can be loaded in any web page, including this GitHub Pages site, with a few lines of JavaScript:

```html
<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@1.7.4/dist/tf.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@teachablemachine/image@0.8.4/dist/teachablemachine-image.min.js"></script>
<script>
  const URL = "https://teachablemachine.withgoogle.com/models/h9uEqm3g2/";
  async function classify(imgElement) {
    const model = await tmImage.load(URL + "model.json", URL + "metadata.json");
    const predictions = await model.predict(imgElement);
    predictions.sort((a, b) => b.probability - a.probability);
    console.log(`${predictions[0].className}: ${(predictions[0].probability * 100).toFixed(1)}%`);
  }
</script>
```
