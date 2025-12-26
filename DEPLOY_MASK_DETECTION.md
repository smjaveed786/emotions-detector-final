# 🚀 Deploy Mask Detection Feature

## Problem
The mask detection feature has been added to the code but is not working because the Supabase Edge Function needs to be redeployed.

## ✅ Solution: Deploy via Supabase Dashboard

### **Step-by-Step Instructions**

#### **1. Open Supabase Dashboard**
- Go to: https://supabase.com/dashboard
- Select your project

#### **2. Navigate to Edge Functions**
- Click on "Edge Functions" in the left sidebar
- Find the `analyze-emotion` function

#### **3. Get the Updated Code**
- Open this file on your computer:
  ```
  c:\Users\smjav\Downloads\is1\emotions\shopj\supabase\functions\analyze-emotion\index.ts
  ```
- **Select ALL** the code (Ctrl+A)
- **Copy** it (Ctrl+C)

#### **4. Deploy the Function**
- In Supabase Dashboard, click on `analyze-emotion` function
- Click "Deploy new version" or "Edit function"
- **Delete** the old code
- **Paste** the new code you copied
- Click "Deploy" or "Save"

#### **5. Wait for Deployment**
- Wait 10-30 seconds for deployment to complete
- You should see "Deployment successful" message

#### **6. Test Mask Detection**
- Go back to your app: http://localhost:8080/dashboard
- **Refresh the page** (F5 or Ctrl+R)
- Start camera or upload an image
- The mask detection card should now appear and work!

---

## 🎯 What to Expect

### **When Mask is Detected:**
```
┌──────────────────────────────────────┐
│ 😷 Mask Detection                    │
│    Face mask detected         Masked │
└──────────────────────────────────────┘
```

### **When No Mask:**
```
┌──────────────────────────────────────┐
│ 😊 Mask Detection                    │
│    No mask detected         Unmasked │
└──────────────────────────────────────┘
```

---

## 🔍 Troubleshooting

### **If mask detection still doesn't work:**

1. **Check Browser Console** (F12)
   - Look for any errors
   - Check if `isMasked` field is in the response

2. **Verify Function Deployment**
   - Go to Supabase Dashboard → Edge Functions
   - Check if `analyze-emotion` shows recent deployment time
   - Check function logs for errors

3. **Clear Browser Cache**
   - Hard refresh: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)
   - Or clear cache in browser settings

4. **Check Response**
   - Open browser DevTools (F12)
   - Go to Network tab
   - Look for `analyze-emotion` request
   - Check if response includes `"isMasked": true/false`

---

## 📝 Alternative: Manual Function Update

If dashboard deployment doesn't work, you can copy-paste this complete function code:

### **Full Updated Function Code**

```typescript
import { serve } from "https://deno.land/std@0.168.0/http/server.ts";

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
};

serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response(null, { headers: corsHeaders });
  }

  try {
    const { imageBase64 } = await req.json();

    if (!imageBase64) {
      throw new Error('No image data provided');
    }

    const LOVABLE_API_KEY = Deno.env.get('LOVABLE_API_KEY');
    if (!LOVABLE_API_KEY) {
      throw new Error('LOVABLE_API_KEY is not configured');
    }

    const prompt = `Analyze the facial expression in this image and return ONLY a valid JSON object with these exact fields:

{
  "age": <estimated age as number or null>,
  "emotion": "<one of: happy, neutral, sad, angry, fear, surprise, disgust>",
  "confidence": <confidence level 0-100>,
  "isSmiling": <true or false>,
  "isMasked": <true if person is wearing a face mask/covering, false otherwise>,
  "isEmergency": <true if fear detected with high confidence, false otherwise>,
  "noFace": <true if no face detected, false otherwise>
}

Important: 
- Return ONLY the JSON object, no other text
- The emotion should be the most prominent emotion visible
- Confidence should reflect how certain you are about the emotion (0-100)
- If the person appears happy or smiling, set emotion to "happy" and isSmiling to true
- Set isMasked to true if the person is wearing any kind of face mask, surgical mask, cloth mask, N95, or face covering
- If masked, try to detect emotion from eyes and visible facial features
- Only set noFace to true if no human face is visible in the image
- Set isEmergency to true ONLY if fear is detected with confidence >= 90

Example response:
{"age": 30, "emotion": "happy", "confidence": 90, "isSmiling": true, "isMasked": false, "isEmergency": false, "noFace": false}`;

    console.log("Calling Lovable AI gateway for emotion analysis...");

    const response = await fetch("https://ai.gateway.lovable.dev/v1/chat/completions", {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${LOVABLE_API_KEY}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        model: "google/gemini-2.5-flash",
        messages: [
          {
            role: "user",
            content: [
              {
                type: "text",
                text: prompt,
              },
              {
                type: "image_url",
                image_url: {
                  url: `data:image/jpeg;base64,${imageBase64}`,
                },
              },
            ],
          },
        ],
        max_tokens: 150,
      }),
    });

    if (!response.ok) {
      const errorText = await response.text();
      console.error("Lovable AI gateway error:", response.status, errorText);

      if (response.status === 429) {
        return new Response(
          JSON.stringify({
            rateLimited: true,
            retryAfterSeconds: 60,
            error: "Rate limit exceeded, please try again later.",
          }),
          {
            headers: { ...corsHeaders, 'Content-Type': 'application/json' },
          }
        );
      }

      if (response.status === 402) {
        return new Response(
          JSON.stringify({
            paymentRequired: true,
            error: "Payment required for AI requests.",
          }),
          {
            headers: { ...corsHeaders, 'Content-Type': 'application/json' },
          }
        );
      }

      throw new Error(`AI gateway error: ${response.status} - ${errorText}`);
    }

    const data = await response.json();
    console.log("Lovable AI response:", JSON.stringify(data, null, 2));

    const content = data.choices?.[0]?.message?.content || "";

    if (!content) {
      console.error("Empty content in AI response");
      throw new Error("Empty response from AI");
    }

    console.log("AI response content:", content);

    let analysisResult;
    try {
      try {
        analysisResult = JSON.parse(content.trim());
      } catch (directParseError) {
        const jsonMatch = content.match(/\{[\s\S]*\}/);
        if (jsonMatch) {
          analysisResult = JSON.parse(jsonMatch[0]);
        } else {
          throw new Error("No JSON found in response");
        }
      }

      if (!analysisResult.emotion) {
        throw new Error("Invalid response format: missing emotion");
      }

      if (analysisResult.emotion === 'fear' && analysisResult.confidence >= 90) {
        analysisResult.isEmergency = true;
      }

      console.log("Parsed analysis result:", analysisResult);
    } catch (parseError) {
      console.error("Failed to parse AI response:", content);
      console.error("Parse error:", parseError);
      analysisResult = {
        age: null,
        emotion: "neutral",
        confidence: 0,
        isSmiling: false,
        isMasked: false,
        isEmergency: false,
        noFace: true,
        error: `Failed to parse response: ${parseError instanceof Error ? parseError.message : 'Unknown error'}`
      };
    }

    return new Response(JSON.stringify(analysisResult), {
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });

  } catch (error) {
    console.error("analyze-emotion error:", error);
    const errorMessage = error instanceof Error ? error.message : "Unknown error";
    return new Response(JSON.stringify({ error: errorMessage }), {
      status: 500,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    });
  }
});
```

---

## ✅ After Deployment

Once deployed, the mask detection will:
- ✅ Automatically detect face masks
- ✅ Show mask status in the dashboard
- ✅ Save mask information to database
- ✅ Work with camera and image uploads

**Good luck with the deployment!** 🚀
