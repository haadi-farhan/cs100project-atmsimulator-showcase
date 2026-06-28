# ATM Account Simulator
ATM Account Simulator (not an ATM) for my first ever CS-100 project.

This public repo serves as a project showcase, containing built files only. Please contact me if you wish to view the source code and detailed documentation.

The app was built entirely from scratch for my CS100 programming assignment. No guidelines or partial codebases were provided. We were taught the basics of C++ and were given program requirements, all of which have been successfully implemented in my app. I received a perfect grade for this assignment.

<br>

## Screenshots
<table>
  <tr>
    <td><a href="https://github.com/user-attachments/assets/ffce5d03-6713-4330-b41f-597c48ba81cd"><img src="https://github.com/user-attachments/assets/ffce5d03-6713-4330-b41f-597c48ba81cd" width="100%" alt="img1"></a></td>
    <td><a href="https://github.com/user-attachments/assets/4a7247f6-f625-4d49-b976-987b35f3586a"><img src="https://github.com/user-attachments/assets/4a7247f6-f625-4d49-b976-987b35f3586a" width="100%" alt="img2"></a></td>
    <td><a href="https://github.com/user-attachments/assets/ef60b721-fe66-47b1-82ea-40bba5d0bf7c"><img src="https://github.com/user-attachments/assets/ef60b721-fe66-47b1-82ea-40bba5d0bf7c" width="100%" alt="img3"></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/user-attachments/assets/5a0f8fb8-9d2e-479f-9105-378c455167f8"><img src="https://github.com/user-attachments/assets/5a0f8fb8-9d2e-479f-9105-378c455167f8" width="100%" alt="img4"></a></td>
    <td><a href="https://github.com/user-attachments/assets/47fc751f-9ec4-4a4c-b6ff-6264edbfb912"><img src="https://github.com/user-attachments/assets/47fc751f-9ec4-4a4c-b6ff-6264edbfb912" width="100%" alt="img5"></a></td>
    <td><a href="https://github.com/user-attachments/assets/402e0cc6-c2e0-4762-8b19-d8b888d02487"><img src="https://github.com/user-attachments/assets/402e0cc6-c2e0-4762-8b19-d8b888d02487" width="100%" alt="img6"></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/user-attachments/assets/13d8b05d-6852-4989-a82e-dc20e0e2a6b6"><img src="https://github.com/user-attachments/assets/13d8b05d-6852-4989-a82e-dc20e0e2a6b6" width="100%" alt="img7"></a></td>
    <td><a href="https://github.com/user-attachments/assets/4d0c1f9f-6e13-42f2-8d3f-c0aba7297adc"><img src="https://github.com/user-attachments/assets/4d0c1f9f-6e13-42f2-8d3f-c0aba7297adc" width="100%" alt="img8"></a></td>
    <td><a href="https://github.com/user-attachments/assets/68047873-53ac-4809-816a-8f68a4ac2f42"><img src="https://github.com/user-attachments/assets/68047873-53ac-4809-816a-8f68a4ac2f42" width="100%" alt="img9"></a></td>
  </tr>
</table>



## Feature overview

* **Account Management**: Create and delete user accounts. Usernames are kept unique to act as identifiers, duplicates cannot exist. Deleting an account requires entering a confirmation phrase.
* **Login/Logout**: Users log in using their username and a 4-digit PIN. Proper logout functionality is included.
* **Deposits**: Deposit money into an account. The system prevents entering integers with more than 9 digits to avoid data type overflows.
* **Withdrawals**: Withdraw money with automatic checks for insufficient funds and daily limits.
* **Balance Inquiry**: View the current account balance on screen.
* **Account Lock**: Automatically locks an account for the session after 3 incorrect PIN attempts. Restarting the program clears the lock.
* **Daily Withdrawal Limit**: Enforces a maximum daily withdrawal limit (set to 10,000 by default).
* **Data Persistence**: Automatically reads and writes data to text files (`userdata.txt` and `transactiondata.txt`) every time data is modified to prevent information loss from power or system failures.
* **Transaction History (Mini Statement)**: Maintains and displays the last 5 transactions per account in-app.
* **Graphical User Interface**: Built entirely with a windowed GUI using SFML and TGUI at a fixed 1066x600 resolution.
* **Startup Check**: Checks data files on launch. If the files fail to open, it shows an error popup and safely closes the program.


## How to run

Simply clone/download the files, open the `/build` folder and run the `ATMProject.exe` file.

### Have fun exploring!
