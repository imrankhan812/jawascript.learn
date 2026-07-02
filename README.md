# jawascript.learn
🟩 1. Spread Operator (...)
Definition:
Spread operator ka kaam kisi bhi pehle se bane hue Array ya Object ke dabbe ko kholna aur uske andar ke saare elements ya properties ko kisi nayi jagah par phailana (copy) hota hai. Iska istemal original data ko kharab kiye bina uski copy banane ya do arrays/objects ko aapas mein jorne ke liye kiya jata hai.

Code Example:
// ====== ARRAY SPREAD EXAMPLE ======
const oldFruits = ["🍎", "🍌"];
const newFruits = ["🥭", "🍇"];

// Dono arrays ka maal naye array mein copy kiya aur ek naya item bhi jora
const allFruits = [...oldFruits, ...newFruits, "🍊"];
console.log(allFruits); 
// Output: ["🍎", "🍌", "🥭", "🍇", "🍊"]


// ====== OBJECT SPREAD EXAMPLE ======
const userBasic = { name: "Mujtaba", role: "Developer" };

// Purane object ki properties copy karke sath naya data jor diya
const userProfile = { ...userBasic, city: "Lakki Marwat", age: 21 };
console.log(userProfile);
// Output: { name: "Mujtaba", role: "Developer", city: "Lakki Marwat", age: 21 }
🟨 2. Rest Operator (...)
Definition:
Rest operator ka kaam bikhre hue ya bache hue (the rest of) elements ko samait kar ek single dabbe (Array ya Object) mein band karna hota hai. Yeh dekhne mein bilkul spread jaisa lagta hai lekin kaam ulta karta hai. Yeh zyadatar Functions ke parameters mein (jab arguments ki tadad fix na ho) ya Object Destructuring mein bacha hua maal ikatta karne ke liye use hota hai.

Code Example:

Jav// ====== FUNCTION PARAMETER REST EXAMPLE ======
// ...prices saare bikhre hue numbers ko samait kar ek array bana dega
function calculateTotal(...prices) {
    // Ab 'prices' ek array hai: [100, 200, 300, 400]
    return prices.reduce((total, p) => total + p, 0);
}

console.log(calculateTotal(100, 200));           // Output: 300
console.log(calculateTotal(100, 200, 300, 400));     // Output: 1000


// ====== DESTRUCTURING REST EXAMPLE ======
const client = {
    clientName: "Alex",
    country: "USA",
    budget: "$500",
    project: "Landing Page"
};

// clientName ko alag nikaala, baqi saari properties 'restOfDetails' object mein chali gayin
const { clientName, ...restOfDetails } = client;

console.log(clientName);    // Output: Alex
console.log(restOfDetails); // Output: { country: 'USA', budget: '$500', project: 'Landing Page' }aScript
