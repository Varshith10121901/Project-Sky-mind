import cv2
from ultralytics import YOLO

model = YOLO("yolov8n.pt")

cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    results = model(frame)

    annotated_frame = results[0].plot()

    cv2.imshow("SkyMind Vision", annotated_frame)

    if cv2.waitKey(1) == 27:
        break
