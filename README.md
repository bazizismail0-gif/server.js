const express = require("express");
const fetch = require("node-fetch");
const cors = require("cors");

const app = express();
app.use(cors());
app.use(express.json());

app.post("/activate", async (req, res) => {
  const { licenseKey } = req.body;

  if (!licenseKey) {
    return res.json({ success: false, message: "No license key provided" });
  }

  try {
    // عوض YOUR_ACCOUNT_ID بالـ Account ID ديالك من Keygen
    const response = await fetch(
      "https://api.keygen.sh/v1/accounts/YOUR_ACCOUNT_ID/licenses/actions/validate-key",
      {
        method: "POST",
        headers: {
          "Content-Type": "application/vnd.api+json",
          "Accept": "application/vnd.api+json",
          "Authorization": `Bearer ${process.env.KEYGEN_TOKEN}`
        },
        body: JSON.stringify({ meta: { key: licenseKey } })
      }
    );

    const data = await response.json();

    if (data.meta && data.meta.valid) {
      return res.json({ success: true, message: "License valid!" });
    } else {
      return res.json({ success: false, message: "Invalid or expired license" });
    }

  } catch (error) {
    return res.json({ success: false, message: "Server error" });
  }
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
