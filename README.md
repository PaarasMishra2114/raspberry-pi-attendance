# Raspberry Pi Attendance System

An offline attendance project for Raspberry Pi that combines fingerprint scanning and face recognition. Attendance is recorded locally in CSV files, so the system does not need continuous internet access to take attendance.

> **Project status:** This checkout is incomplete and is not ready to run as-is. It does not include `constants.py`, the face-recognition model, or all required camera assets. See [Setup and current limitations](#setup-and-current-limitations) before using it.

## What it does

- Enrolls student details and fingerprint templates using the admin program.
- Captures face images for training a face-recognition model.
- Records attendance when a fingerprint or recognized face is detected.
- Saves attendance by date and subject in local CSV files.
- Provides keypad actions to select a subject, view the fingerprint count, copy a subject's attendance file, and remove selected rolls.

## How it works

### System overview

```mermaid
flowchart LR
    Student[Student] --> Sensor[Fingerprint sensor]
    Student --> Camera[Camera]
    Sensor --> Pi[Raspberry Pi attendance app]
    Camera --> Pi
    Keypad[4x4 keypad] --> Pi
    Pi --> Records[Local CSV attendance files]
    Admin[Admin enrollment program] --> Pi
    Admin --> Templates[Fingerprint templates and face model]
```

### Enrollment and attendance flow

```mermaid
flowchart TD
    A[Run admin.py on Raspberry Pi] --> B[Enter student name and roll]
    B --> C[Capture and store fingerprint template]
    C --> D[Capture face samples]
    D --> E[Run Train Image Dataset]
    E --> F[Save trainer/trainer.yml]
    G[Run main.py] --> H[Select subject on keypad]
    H --> I[Fingerprint and face checks run concurrently]
    I --> J{Which check returns first?}
    J --> K[Look up student record]
    K --> L[Append roll, name, and time to dated subject CSV]
```

### Data files

| File or directory | Purpose |
| --- | --- |
| `studentdata.csv` | Enrolled fingerprint ID, roll, name, department, and semester |
| `data/DD-MM-YYYY_<subject>.csv` | Attendance entries for a date and subject |
| `dataset/` | Captured face samples used to train the recognizer |
| `trainer/trainer.yml` | Trained face-recognition model loaded by `main.py` |
| `haarcascade_frontalface_default.xml` | Face detector loaded by both programs |

These files can contain personal and biometric-related records. Keep them private, restrict access to the Raspberry Pi, and do not upload real student data or face/fingerprint data to a public repository.

## Setup and current limitations

This project is intended for a Raspberry Pi with the required hardware attached. It cannot run on a standard Windows computer because it uses Raspberry Pi GPIO, a Pi camera, and a serial fingerprint sensor.

Before running, provide the project-specific assets and configuration that are not present in this checkout:

- `constants.py`, defining `PASSCODE`, `STUDENT_STRENGTH`, `SUBJECTS`, `DEPT`, and `SEM`.
- `haarcascade_frontalface_default.xml`, the OpenCV face-detection cascade.
- A trained model at `trainer/trainer.yml` before starting `main.py`.
- Camera, keypad, and fingerprint sensor connected and configured on the Pi.

Install the project's Python dependencies on the Raspberry Pi using its supported package-management approach. The source imports `PyFingerprint`, `luma.core`, `RPi.GPIO`, `evdev`, OpenCV with the `cv2.face` module, NumPy, and `picamera2`. The display module is currently optional/commented out in `main.py`.

The original project instructions recommend installing packages with `--break-system-packages`; this can affect the system Python installation. Prefer the Raspberry Pi OS-supported installation method for your OS version and hardware, and verify that the camera and sensor libraries work before running the application.

## Running on Raspberry Pi

1. Copy the project and required assets/configuration to the Raspberry Pi.
2. Connect and test the camera, fingerprint reader, and keypad.
3. Run `admin.py` from a local graphical session (VNC or HDMI) to enroll students and capture face samples.
4. Choose **Train Image Dataset** in the admin menu to generate `trainer/trainer.yml`.
5. Run `main.py` to select a subject and take attendance.

For automatic startup, the earlier project instructions use `cron` to run a shell script that changes to the project directory and starts `main.py`. Configure this only after manual startup works and the Pi has access to the required hardware.

## Known gaps

- `constants.py` and the model/cascade assets are not included in this repository snapshot, so a fresh clone cannot start without them.
- `main.py` expects a configured face model and student records.
- Attendance is stored in CSV files; this implementation does not use SQLite.
- Identification accuracy and attendance processing-time measurements have not been independently measured or verified for this codebase.
- The code uses local files. Syncthing or another sharing method would need to be configured separately if attendance files should be shared.

## Hardware referenced by the original project

- Raspberry Pi 4
- R307 fingerprint reader and USB-to-TTL adapter
- I2C OLED display (display integration is currently disabled in `main.py`)
- Raspberry Pi camera
- 4x4 keypad and jumper wires

## License

This project is licensed under the [MIT License](LICENSE).
