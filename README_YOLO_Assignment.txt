YOLO Assignment - Notebook Pack

Included notebooks (matching the assignment submission names):
1. student_name_fire_smoke_detection.ipynb
2. student_name_object_counting.ipynb
3. student_name_visioneye_mapping.ipynb
4. student_name_neural_ocean_detection.ipynb

How to use:
- Upload/open each notebook in Google Colab.
- Select a GPU runtime before training tasks (1 and 4).
- Run cells from top to bottom.
- Enter your Roboflow API key when prompted. Do not place the key in a shared/public notebook.
- Upload the required video(s) for tasks 1-3 and multiple test images for task 4 when prompted.
- For task 2, adjust the counting line coordinates to match your video. For task 3, adjust the VisionEye point.
- Complete the Final observations sections based on the outputs you actually obtain.
- Rename `student_name` in each filename to your own name before submission.

Notes:
- The notebooks use current Ultralytics YOLO26 nano checkpoints (`yolo26n.pt`) and current `solutions.ObjectCounter` / `solutions.VisionEye` APIs. The assignment PDF does not mandate a YOLO generation. If your instructor requires YOLOv8 specifically, change the model checkpoint to `yolov8n.pt` in the relevant cells.
- Roboflow dataset export uses the YOLOv8 export-format identifier (`download("yolov8")`); this is the dataset annotation format, not a requirement to use a YOLOv8 architecture.
- Dataset class names are read from each downloaded `data.yaml`, not guessed.
- The videos and test images are not included; use your own or the instructor-provided media.
