# DICOM File Handling App 🌟: Client

## Description
A MERN web application for managing medical images. Users upload DICOM files, the standard format for medical images. The app extracts important information from each file, such as patient details and imaging parameters, and saves it in a database. Users can then view this information whenever they need it. It works like a digital filing cabinet for medical images.

### Instructions to Run the App
1. The frontend and backend are in separate repositories. See the [server repository](https://github.com/krishnaprasad45/DICOM_File_Handler-Server).
2. Clone this repository: `git clone https://github.com/krishnaprasad45/DICOM_File_Handler-Client.git`
3. Install the dependencies: `npm install`
4. Start the development server: `npm run dev`
5. Create your own `.env` file with the variables below. Secret values are not included in this repository.

### Environment variables

| Variable | Purpose |
| --- | --- |
| `VITE_APIURL` | Address of the backend server |


### Authentication
The app uses JSON Web Tokens (JWT) for authentication.


### Tools, libraries and technologies
1. React + Vite
2. Tailwind CSS
3. TypeScript
4. React Toastify (for pop-up messages)
5. Axios (to fetch data from the API)
6. Lodash (for debouncing, which delays a function until the user stops typing)
7. JWT (to authenticate users)
8. ESLint (to maintain consistent coding standards and identify potential errors)

### Optimization Techniques Used

- **React.memo:** Remembers the last rendered output of a component and skips re-rendering if its props have not changed.
- **useCallback:** Caches functions so that they are not recreated on every render.
- **useMemo:** Caches calculated values and recalculates them only when needed.
- **React.lazy:** Loads components only when they are needed.
- **Debounce:** Delays the search until the user stops typing, which avoids unnecessary work.
- **Component Separation:** Breaks the interface into smaller, reusable pieces that are easier to load and maintain.



<a href="https://github.com/krishnaprasad45/DICOM_File_Handler-Server"><h2>View the server-side code 🌟</h2></a>

---

### Demo video

[![Thumbnail](https://drive.google.com/uc?export=view&id=1yhOjVh1TkN3pu1f5-N6OXXJlqBXKAVtG)](https://drive.google.com/file/d/1ATUjrt2762PaMdyxfLyz6zc1XfcNVztJ/view?usp=drive_link)
