<img src="https://github.com/JoeyHammoth/SleepyBell/blob/main/Images/wiki_img.png" alt="logo" width="250">

# What is SleepyBell?

SleepyBell is a modern, feature-rich alarm clock and sleep tracking application designed for iOS devices. Built using SwiftUI and native iOS frameworks, SleepyBell not only allows users to set and manage multiple alarms but also collects, aggregates, and visualizes sleep data. Its sleek, intuitive interface and robust functionality make it a powerful tool for anyone looking to improve their sleep habits and wake up on time.

---

# What is SleepyBell used for?

SleepyBell is used for:

- **Setting Alarms:**  
  Users can create a primary alarm (their ideal wake-up time) and multiple secondary alarms that trigger in intervals. This system ensures that even if the primary alarm is missed, additional reminders help the user wake up.

- **Sleep Tracking:**  
  By recording the times when the user wakes up and when they go back to sleep, SleepyBell gathers vital data about sleep patterns.

- **Data Visualization:**  
  With built-in charts and heat maps, users can view detailed statistics and insights about their sleep habits over time. The app displays both scatter plots (for individual sleep events) and heat maps (for aggregated, hourly data).

- **Personalization and Settings:**  
  SleepyBell provides customizable settings for alarm sounds, visual themes (day/night modes), and font modifications to match the user’s preferences and lifestyle.

- **Notification Management:**  
  The app leverages local notifications to remind users to wake up. It also allows users to view, modify, or delete scheduled notifications.

---

# What Problem does SleepyBell Solve?

SleepyBell addresses several common challenges:

- **Inconsistent Wake-Up Habits:**  
  Many users struggle with waking up on time due to oversleeping or hitting the snooze button repeatedly. SleepyBell combats this by setting up a series of alarms and notifications, ensuring that users receive multiple cues to wake up.

- **Lack of Sleep Awareness:**  
  Without feedback, it’s difficult to know whether one’s sleep habits are healthy. SleepyBell tracks sleep and wake times and provides visual statistics, enabling users to analyze their sleep patterns and adjust their routines accordingly.

- **Complexity of Sleep Data:**  
  Aggregating and understanding sleep data can be challenging. SleepyBell transforms raw sleep event data into easy-to-read charts and heat maps, offering actionable insights in a user-friendly manner.

---

# How does SleepyBell Work?

SleepyBell works by seamlessly integrating several core iOS technologies and modern design principles:

- **SwiftUI Interface:**  
  The app is built with SwiftUI, which provides a declarative, reactive, and highly customizable user interface. It features smooth animations, transitions, and gesture recognizers (e.g., for dragging to dismiss views).

- **Local Notifications:**  
  SleepyBell uses `UNUserNotificationCenter` to schedule and manage local notifications. Alarms are set based on user-defined times, and notifications include custom sounds and messages to prompt the user to wake up.

- **Data Persistence with Core Data:**  
  User alarms, settings, and sleep statistics are stored in Core Data. Custom extensions on Core Data entities handle the conversion between binary data and native Swift arrays/dictionaries using JSON encoding/decoding.

- **Sleep Data Aggregation and Visualization:**  
  The app collects detailed sleep events and aggregates them into hourly bins for charting. It uses the Charts framework to display scatter plots and heat maps, allowing users to interact with the data through zoom and pan gestures.

- **Dummy Data Generation for Testing:**  
  SleepyBell includes a dummy data mode that generates random sleep and wake times as well as dates. This feature helps with testing the visualization components without relying on live user data.

---

# What Design Principles Underlie SleepyBell?

SleepyBell’s design is driven by several key principles:

- **User-Centric Design:**  
  The interface is designed with simplicity and clarity in mind, ensuring that users can quickly access key features like alarms, notifications, and statistics. The focus is on providing an intuitive experience.

- **Modularity and Reusability:**  
  The project is structured into clear, modular components (e.g., separate views for settings, notifications, statistics, etc.). This separation of concerns makes the codebase easier to maintain, test, and extend.

- **Performance and Efficiency:**  
  By leveraging SwiftUI’s declarative syntax and native iOS frameworks like Core Data and UserNotifications, SleepyBell is optimized for smooth performance and responsiveness, even on older devices.

- **Visual Feedback and Interactivity:**  
  Thoughtful use of animations, transitions, and interactive charts provides immediate visual feedback. The design not only informs but also engages users, encouraging them to explore their sleep data.

- **Scalability and Future-Proofing:**  
  The codebase follows modern architectural patterns, making it easier to add new features (such as advanced analytics or integrations with other health apps) without overhauling the existing structure.

---

# How Does SleepyBell Accomplish Its Goals?

SleepyBell achieves its objectives through the following methods:

- **Robust Alarm Management:**  
  By allowing multiple alarms and handling scheduling via local notifications, the app ensures that users are repeatedly reminded to wake up, reducing the risk of oversleeping.

- **Accurate Data Collection:**  
  SleepyBell records detailed timestamps for both sleep and wake events. The use of Core Data ensures that this information is stored persistently and can be analyzed over long periods.

- **Data-Driven Insights:**  
  Aggregation of sleep events into charts and heat maps turns raw data into actionable insights. Users can see trends, identify problematic patterns, and adjust their routines for better sleep quality.

- **Customizability and Personalization:**  
  Users can tailor their experience through settings that adjust the look and feel of the app, choose different alarm sounds, and modify the number of alarms and notifications. This flexibility increases user satisfaction and adherence to healthy sleep habits.

- **Interactive and Engaging UI:**  
  The use of SwiftUI, along with smooth animations and gesture controls, makes the app enjoyable to use. Interactive charts (with zoom and pan capabilities) encourage users to delve deeper into their sleep statistics.

- **Continuous Improvement:**  
  With a modular architecture and comprehensive documentation, the SleepyBell project is designed to evolve. Contributions from the open-source community can easily extend functionality, incorporate user feedback, and adapt to new iOS features over time.

---

# Additional Sections

## Installation

1. **Clone the Repository:**  
   ```bash
   git clone https://github.com/JoeyHammoth/SleepyBell.git
   ```

2. **Open in Xcode:**  
   Open the `SleepyBell.xcodeproj` file in Xcode 13 or later.

3. **Build and Run:**  
   Select your target device or simulator, then build and run the project.

## Usage

- **Setting Alarms:**  
  Use the main interface to set a primary alarm and additional secondary alarms.

- **Managing Notifications:**  
  Navigate to the Notifications section to view and modify scheduled alarms.

- **Viewing Statistics:**  
  Check out the Statistics section to see interactive charts and heat maps detailing your sleep patterns.

## License

SleepyBell is released under the MIT License. See the [LICENSE](LICENSE) file for details.

## Future Enhancements

- **Integration with HealthKit**
- **Advanced Analytics**
- **Customizable Themes**
- **Cross-Platform Support**
