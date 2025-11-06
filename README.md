<div class = "container">
            <h1>Password Generator</h1>

            <div class = "password-container ">
                <input type ="text" id = "password" readonly>
                <i class = "far fa-copy" id = "copy-btn" title = "Copy to clipboard"></i>
            </div>

            <div class = "options">
                <div class = "option">
                    <label for = "length">Password Length</label>

                    <div class = "range-container">
                        <input type = "range" id = "length" min = "6" max = "24" value = "12">
                        <span id = "length-value">12</span>
                    </div>
                </div>

                <div class = "option">
                    <label for = "uppercase">Include Uppercase</label>
                    <input type = "checkbox" id = "uppercase" checked>

                </div>

                <div class = "option">
                    <label for = "lowercase">Include Lowercase</label>
                    <input type = "checkbox" id = "lowercase" checked>

                </div>

                 <div class = "option">
                    <label for = "numbers">Include Numbers</label>
                    <input type = "checkbox" id = "numbers" checked>

                </div>

                 <div class = "option">
                    <label for = "symbols">Include Symbols</label>
                    <input type = "checkbox" id = "" checked>

                </div>
            </div>

            <button id = "generate-btn">
                <i class = "fas fa-key"></i>
                Generate Password
            </button>

            <div class = "strength-container">
                <p>Password Strength: <span id = "strength-label">Medium</span></p>
                <div class = "strength-meter">
                    <div class = "strength-bar"></div>
                </div>
            </div>
                    
        </div>


window.addEventListener("DOMContentLoaded", makePassword);

copyButton.addEventListener("click", () => {
    if (!passwordInput.value) return

    navigator.clipboard.writeText(passwordInput.value).then(() => showCopySuccess())
    .catch((error) => console.log("Could not copy", error));
    
});

function showCopySuccess () {
    copyButton.classList.remove("far","fa-copy");
    copyButton.classList.add("fas","fa-check");
    copyButton.style.color = "#48bb78";

    setTimeout (() => {
        copyButton.classList.remove("fas","fa-check");
        copyButton.classList.add("far","fa-copy");
        copyButton.style.color = "";
    }, 1500);

}


copy-btn {
    cursor: pointer;
    color: #718096;
    font-size: 1.1rem;
    width: 35px;
    height: 35px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 50%;
}

#copy-btn:hover {
    color: var(--primary-color);
}


.options {
    margin-bottom: 2rem;
    background-color: #f8fafc;
    padding: 1.5rem;
    border-radius: 10px;
    box-shadow: 0px 2px 5px rgba(0, 0, 0,0.05);
}


.option {
    display: flex;
    justify-content: space-between;align-items: center;
    margin-bottom: 
}
