Welcome to the Doroha-Simulator Wiki!

# Introducing Doroha-Simulator

Hello, and thank you for visiting! I'm a software engineer passionate about solving intricate problems that mirror real-life challenges. Today, I'm thrilled to share my latest project with you: the Doroha-Simulator, a cutting-edge traffic simulation application. Drawing inspiration from Juraj Majerik's Uber Clone project, Doroha-Simulator employs sophisticated algorithms and geospatial data to craft efficient travel paths while adeptly dodging traffic jams.

At its core, Doroha-Simulator is akin to a simplified version of Google Maps Directions. It focuses on a condensed map area and considers simpler factors influencing routes like traffic conditions and shortest possible paths.

## Concept

The essence of Doroha-Simulator is to emulate the experience of navigating from point A to point B, aiming to select the quickest possible route given various considerations that we'll explore further.

![](https://private-user-images.githubusercontent.com/24784589/243142584-5f02bddd-b5cc-4cd2-b0fd-84253cf23619.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTE5MDYwMDcsIm5iZiI6MTcxMTkwNTcwNywicGF0aCI6Ii8yNDc4NDU4OS8yNDMxNDI1ODQtNWYwMmJkZGQtYjVjYy00Y2QyLWIwZmQtODQyNTNjZjIzNjE5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAzMzElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMzMxVDE3MjE0N1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTc4NDUwZTgwMmRhYTgxMTNhZjJmODgwY2ZiNzUwZTIzNTQ5MDBjMDllMmQzMzZkYzE0ZDdhZWMwMDhkMzk2OTQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.EjusgXC2yB9WCEMj70-5pyAXWAjaJ1lUIS6vJicZqF0)

### Main Components
![](https://private-user-images.githubusercontent.com/24784589/243142598-60004444-6a95-44d7-bc8e-0af704c60dd5.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTE5MDYwMDcsIm5iZiI6MTcxMTkwNTcwNywicGF0aCI6Ii8yNDc4NDU4OS8yNDMxNDI1OTgtNjAwMDQ0NDQtNmE5NS00NGQ3LWJjOGUtMGFmNzA0YzYwZGQ1LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAzMzElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMzMxVDE3MjE0N1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWMzMGEwZTcxYTUyM2QyMjQxMWRiNTY4MDBhMGQ3NDEwZmI1YWZkMWZjZDhjYTk2YjM0ZjIzMmFjOGYxOGFhY2ImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.eR3zZJ9hURqY3drE2PuS09_GphWrhLXU5NDiwGTi9zI)

Doroha-Simulator is built upon several key components, each playing a vital role in the overall functionality:

- **Simulation Engine:** The heart of our application, this engine generates rides from point A to point B and interfaces with the API component. It incorporates time-based simulation rules that vary depending on the current hour, mimicking real-world driving conditions.

- **API:** This component is at the forefront of the app's logic, responsible for selecting routes, calculating estimated times of arrival (ETAs), and handling other core functionalities.

- **Database:** A repository for storing user data, traffic conditions, and other relevant information critical to the simulation's accuracy and responsiveness.

- **Frontend:** The user interface of Doroha-Simulator showcases a simplistic map view with animated cars en route to their destinations. Alongside the map, a trip list with corresponding ETAs provides users with real-time updates. Further enhancements, including a dashboard for app metrics, are planned to enrich the user experience.



Stay tuned as we delve deeper into each component, uncovering the technical marvels behind Doroha-Simulator. Whether you're a fellow developer intrigued by the underlying technology or simply curious about the mechanics of traffic simulation, there's something here for everyone.