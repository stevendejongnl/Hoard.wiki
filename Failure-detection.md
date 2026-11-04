# Failure detection

Hoard can watch the camera while a print runs and tell you when the print looks failed, for example when it turns into loose strings of filament. It is **off** until you give it a detector, and everything about it stays hidden while it is off.

## What happens

While the printer prints, Hoard asks a detector about the camera image every few seconds. When enough of the newest images look failed (3 of the newest 5 by default), Hoard:

- shows a banner above every page with the image, the print and how sure the detector is, and the buttons **Real** and **False alarm**, and **Pause print** while the print runs;
- sends a push notification that opens the Detections page;
- lists a fault on the System page for as long as the alert lasts;
- pauses the print, if you set the action to pause (the default only notifies).

It raises one alert per print. A detector that is down is shown as unavailable and never counts as a failure.

![The dashboard while a print looks failed: the banner above the page and the strip under the camera](https://raw.githubusercontent.com/stevendejongnl/Hoard/main/docs/screenshots/dashboard-alert.png)

## The detector

Hoard asks a detector that you run yourself. Choose it with `DETECTOR_BACKEND`:

| Value | What judges the image | Needs |
|---|---|---|
| `obico` (default) | Obico's `ml_api`, a container that runs in your network | `DETECTOR_URL` |
| `vision` | A vision model, over its web API | `VISION_API_KEY` |
| `chained` | `ml_api` judges every image, the vision model only the ones in a borderline band, and either covers for the other when it is down | both |

**A vision model is a service outside your network: the camera image is sent to it.** The settings say so while a vision backend is chosen. Keep people out of the camera's view.

### Running Obico's `ml_api`

`ml_api` is the part of Obico's server that holds the model. Hoard runs it unmodified as a separate service. Obico's code is under the AGPL-3.0; the model weights come with no licence of their own that could be found, so do not copy them into another project without asking Obico.

There is no current published image, so you build it from Obico's source at a pinned commit:

1. `k8s/optional/build-ml-api.sh` builds the image and pushes nothing. Push it yourself, to a private package.
2. `k8s/optional/ml-api.yaml` is a deployment, a service and a network policy that lets only Hoard in. `kubectl apply -f k8s/` does not include it. A private package needs an image pull secret in the namespace; a public one does not.
3. Give the Hoard deployment `DETECTOR_URL=http://ml-api:3333`.

`ml_api` fetches the camera image itself, from `DETECTOR_SNAPSHOT_URL`. The default is Hoard's own in-cluster address (`http://hoard/api/webcams/0/snapshot`), because the public address asks for a login. `ml_api` waits only 0.1 seconds to connect to that address, so it has to be close.

What was measured with the real container: on a desktop computer it needs about 5.5 seconds of CPU time per image and 371 MiB of memory once the model is loaded. In a small cluster it took 6.4 to 7.3 seconds per image (9.5 for the first), 295 MiB, and the connect time from the Hoard pod to the snapshot address and to `ml_api` was 0.05 seconds. The network policy kept another pod out and let Hoard in. **Not measured:** a real failed print, and how many false alarms it gives over a full print.

## Settings

The detector and its secrets are environment variables (see [Configuration](Configuration)). The rest can be changed on the System page, on the **Failure detection** page, while Hoard runs. A change is saved by itself after a short pause, and the page says Saved:

![The failure detection settings on the System page](https://raw.githubusercontent.com/stevendejongnl/Hoard/main/docs/screenshots/detection-settings.png)

| Setting | Default | What |
|---|---|---|
| Watch prints | on | Switches the watching off without removing the detector |
| Limit | 50% | A score at or above it looks failed |
| Look every | 10 seconds | The time between two images |
| Frames that must look failed, out of the newest | 3 of 5 | One bad image is noise |
| When it looks failed | Notify me | Or pause the print and notify me |

Nothing about the limit was tuned on real prints. Obico's model scores every box it finds, so start in notify mode and watch the scores.

## The Detections page

`/detections`, reached from the strip under the camera, from the System page or from the push notification. One row per alert: its image with a box where the detector saw a failure, the print, the time, the score and the verdict buttons. Pressing the active button takes the verdict back. Filter by verdict, or select rows and label them at once.

![The Detections page: one row per alert, with its image, the score and the verdict buttons](https://raw.githubusercontent.com/stevendejongnl/Hoard/main/docs/screenshots/detections.png)

Your verdicts have two uses:

- **A suggested limit.** With at least three labelled alerts and some false alarms, the System page suggests a limit just above the false alarms, or between them and the real failures. **Use** fills it in and saves it. Hoard never changes the limit itself.
- **A dataset.** `GET /api/detection/dataset` downloads a zip with `labels.csv` and the images of the labelled alerts (a real alert is `failure`, a false alarm is `good`). It is your own data, for training a detector of your own.

## Measuring a detector

`python -m app.detector_evaluation images/manifest.json --detector-url http://localhost:3333` serves a folder of images, asks the detector about each one and prints the scores per tier, with the share of failures caught and of good prints flagged at several limits. The tiers go from easy to hard: obvious, partial and early failures, and good prints and hard negatives (good prints that look wrong, such as stringing, supports, a dark filament or a reflection).

The manifest lists `{"file", "tier"}` for each image and may add `source` and `licence`. Keep the images out of a public repository: most photos of failed prints have an unclear licence, and a frame of your own camera may show people. The command was run once on five synthetic images, so it works, but **no real image set has been scored yet**.

## Not done

- A live overlay with boxes on the camera stream. Boxes are drawn on the image that was saved with an alert.
- Fine-tuning Obico's model. The licence of its weights is unknown.
- A run of the vision backend against the live service: it is tested with fakes only.
