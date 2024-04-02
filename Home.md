Welcome to the Doroha-Simulator Wiki!

# Introducing Doroha-Simulator

Welcome, and thanks for stopping by! I'm a dedicated software engineer who thrives on tackling complex issues reflective of actual challenges faced in the real world. I'm excited to present my newest endeavor to you: the Doroha-Simulator, an advanced application designed for traffic simulation. Inspired by Juraj Majerik's work on the Uber Clone project, the Doroha-Simulator utilizes advanced algorithms and geospatial information to develop optimal travel routes, all while skillfully avoiding congestion.

At its heart, the Doroha-Simulator is an automated journey simulation tool that showcases vehicle movement on a map, fully orchestrated by the system with no user interaction beyond observation. It animates vehicles navigating through a specified map area, where their movement is calculated to closely emulate real-life travel dynamics. This is achieved by taking into account factors like the maximum allowable speed, the type of surface being traveled on...etc The simulation aims to deliver a realistic representation of how vehicles move, offering users a visual experience of travel paths without the need for input, focusing solely on the spectacle of simulated movement


### The term "Doroha Simulator" can be broken down into two words with distinct meanings:

Doroha: This word is of Slavic origin, commonly found in languages like Ukrainian and Russian, where it translates to "road" or "path". It conveys the concept of travel, journey, or the medium through which movement occurs.
Simulator: A simulator is a system or software designed to model or replicate the conditions of a process or operation. In technology and software development, simulators are used to recreate real-world scenarios in a controlled environment for testing, training, or educational purposes.

## Concept

The essence of Doroha-Simulator is to emulate the experience of navigating from point A to point B, aiming to select the quickest possible route given various considerations that we'll explore further.

![](https://private-user-images.githubusercontent.com/24784589/243142584-5f02bddd-b5cc-4cd2-b0fd-84253cf23619.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTE5MDYwMDcsIm5iZiI6MTcxMTkwNTcwNywicGF0aCI6Ii8yNDc4NDU4OS8yNDMxNDI1ODQtNWYwMmJkZGQtYjVjYy00Y2QyLWIwZmQtODQyNTNjZjIzNjE5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAzMzElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMzMxVDE3MjE0N1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTc4NDUwZTgwMmRhYTgxMTNhZjJmODgwY2ZiNzUwZTIzNTQ5MDBjMDllMmQzMzZkYzE0ZDdhZWMwMDhkMzk2OTQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.EjusgXC2yB9WCEMj70-5pyAXWAjaJ1lUIS6vJicZqF0)

## Main Components
![](https://private-user-images.githubusercontent.com/24784589/243142598-60004444-6a95-44d7-bc8e-0af704c60dd5.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTE5MDYwMDcsIm5iZiI6MTcxMTkwNTcwNywicGF0aCI6Ii8yNDc4NDU4OS8yNDMxNDI1OTgtNjAwMDQ0NDQtNmE5NS00NGQ3LWJjOGUtMGFmNzA0YzYwZGQ1LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAzMzElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMzMxVDE3MjE0N1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWMzMGEwZTcxYTUyM2QyMjQxMWRiNTY4MDBhMGQ3NDEwZmI1YWZkMWZjZDhjYTk2YjM0ZjIzMmFjOGYxOGFhY2ImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.eR3zZJ9hURqY3drE2PuS09_GphWrhLXU5NDiwGTi9zI)

Doroha-Simulator is built upon several key components, each playing a vital role in the overall functionality:

- **Simulation Engine:** The heart of our application, this engine generates rides from point A to point B and interfaces with the API component. It incorporates time-based simulation rules that vary depending on the current hour, mimicking real-world driving conditions.

- **API:** This component is at the forefront of the app's logic, responsible for selecting routes, calculating estimated times of arrival (ETAs), and handling other core functionalities.

- **Database:** A repository for storing user data, traffic conditions, and other relevant information critical to the simulation's accuracy and responsiveness.

- **Frontend:** The user interface of Doroha-Simulator showcases a simplistic map view with animated cars en route to their destinations. Alongside the map, a trip list with corresponding ETAs provides users with real-time updates. Further enhancements, including a dashboard for app metrics, are planned to enrich the user experience.



Stay tuned as we delve deeper into each component, uncovering the technical marvels behind Doroha-Simulator. Whether you're a fellow developer intrigued by the underlying technology or simply curious about the mechanics of traffic simulation, there's something here for everyone.