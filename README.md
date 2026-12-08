
# Traffic Vision

### Real-Time Object Detection for Traffic Cameras

Traffic Vision is a computer vision and traffic analytics system designed to transform traffic camera footage into meaningful vehicle detection data through an interactive web dashboard.

Developed as a senior capstone project at Kennesaw State University, Traffic Vision explores how artificial intelligence and computer vision can improve traffic monitoring and reduce the need for manual video analysis.

## Project Resources

- [Official Project Website](https://project-rto.github.io/real-time-object-detection-for-traffic-cameras/)
- [Final Project Report](assets/SP-104-RT-FinalReport.pdf)
- [Final Presentation and Demonstration](https://youtu.be/zkqK6TmLUbI)

## Project Information

| Category | Details |
|---|---|
| Project ID | SP 104 |
| University | Kennesaw State University |
| Course | CS 4850 - Senior Project |
| Semester | Fall 2026 |
| Instructor | Sharon Perry |

## Core Features

- AI-powered vehicle detection
- Annotated traffic video streams
- Vehicle classification
- REST API integration
- Interactive React dashboard
- Traffic analytics interface

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| YOLO26n | Object detection |
| OpenCV | Video processing |
| PyTorch | Deep learning |
| FastAPI | Backend API |
| React | Frontend dashboard |
| JavaScript | Frontend functionality |
| Git and GitHub | Version control |

## System Architecture

Traffic Vision uses a modular architecture consisting of four primary components:

1. Video Processing - Captures and processes traffic video frames using OpenCV.
2. Object Detection - Identifies and classifies vehicles using YOLO26n.
3. Backend API - Processes detection results and serves data through FastAPI.
4. Frontend Dashboard - Displays annotated footage and traffic information through React.

## Development Team

| Team Member | Role |
|---|---|
| Ebube Nwachukwu | Team Leader / Programmer |
| Danielle Henry | Programmer |
| Emmanuel Durojaiye | Tester |
| Tiffany Strickland | Documentation |

## Testing and Results

The prototype successfully passed 7 out of 10 documented test cases, validating local video processing, vehicle detection, API functionality, and annotated video streaming.

## Future Improvements

- Live Georgia 511 traffic camera integration
- Improved vehicle tracking
- Directional vehicle counting
- Historical traffic analytics
- Persistent analytics storage
- Cloud deployment and scalability

## Acknowledgments

Developed as part of the Computer Science Senior Capstone program at Kennesaw State University under the instruction of Professor Sharon Perry.

---

Traffic Vision | SP 104 | Fall 2026
