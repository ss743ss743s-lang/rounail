import React, { useState, useEffect } from 'react';
import { MapPin, Instagram, MessageCircle, Star, Sparkles, Clock, AlertCircle, Phone, Send, Loader2 } from 'lucide-react';

// --- Gemini API Configuration and Utilities ---

// Use a placeholder for the API key, as the environment will inject it.
const apiKey = ""; 
const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;

// Function to call the Gemini API with exponential backoff
const callGeminiAPI = async (prompt, systemInstruction) => {
  const payload = {
    contents: [{ parts: [{ text: prompt }] }],
    systemInstruction: { parts: [{ text: systemInstruction }] },
  };

  let response = null;
  let delay = 1000;
  const maxRetries = 3;

  for (let i = 0; i < maxRetries; i++) {
    try {
      response = await fetch(apiUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });

      if (response.ok) {
        break; // Success, exit loop
      }

      // If response is not OK, delay and retry (for transient errors)
      if (i < maxRetries - 1) {
        await new Promise(resolve => setTimeout(resolve, delay));
        delay *= 2;
      } else {
        // Last retry failed
        throw new Error(`API request failed with status: ${response.status}`);
      }

    } catch (error) {
      if (i < maxRetries - 1) {
        await new Promise(resolve => setTimeout(resolve, delay));
        delay *= 2;
      } else {
        throw new Error(`API fetch error: ${error.message}`);
      }
    }
  }
  
  if (!response || !response.ok) {
      throw new Error("Failed to get a successful response from the API after multiple retries.");
  }
  
  const result = await response.json();
  const text = result?.candidates?.[0]?.content?.parts?.[0]?.text || "抱歉，無法生成設計靈感。請稍後再試。";
  
  return text;
};

// --- New LLM-Powered Component ---

const NailArtInspiration = () => {
  const [prompt, setPrompt] = useState('');
  const [inspiration, setInspiration] = useState('');
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState(null);

  const systemPrompt = "你是一位世界頂級美甲設計師。請根據用戶提供的場合、心情或主題，設計一個獨特、具體且富有美感的指甲設計概念。用繁體中文回覆。結果必須包含：1. 主題名稱 (使用粗體) 2. 顏色搭配 3. 造型細節（圖案、飾品、線條等） 4. 適合的場合/心情。請以清晰、分段的專業文案格式輸出。";

  const generateInspiration = async () => {
    if (!prompt.trim()) {
      setError("請輸入您的主題或心情（例如：夏日海邊、優雅婚禮、復古風）");
      return;
    }
    
    setIsLoading(true);
    setError(null);
    setInspiration('');

    try {
      const result = await callGeminiAPI(prompt, systemPrompt);
      setInspiration(result);
    } catch (e) {
      setError(`生成失敗，請檢查網路連線或稍後再試。`);
      console.error("Gemini API Error:", e);
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <div className="space-y-6 animate-fadeIn">
      <div className="text-center mb-6">
        <h3 className="text-xl font-serif text-[#8a766e] flex items-center justify-center gap-2">
          <Sparkles className="w-5 h-5 text-[#8a766e]" /> AI 美甲靈感生成器
        </h3>
        <p className="text-stone-500 text-sm mt-2">告訴我們您的主題或心情，讓 AI 立即為您設計專屬美甲！</p>
      </div>

      {/* 輸入區 */}
      <div className="bg-white/80 backdrop-blur-sm p-4 rounded-2xl shadow-md border border-stone-100">
        <textarea
          className="w-full p-3 border border-stone-200 rounded-xl focus:ring-[#bfaea6] focus:border-[#bfaea6] resize-none transition-all duration-200 text-stone-700"
          rows="3"
          placeholder="例如：秋季的奶茶色系，適合日常上班"
          value={prompt}
          onChange={(e) => {
            setPrompt(e.target.value);
            if (error) setError(null);
          }}
          disabled={isLoading}
        />
        <button
          onClick={generateInspiration}
          disabled={isLoading}
          className={`w-full mt-3 flex items-center justify-center py-3 rounded-xl font-bold transition-all duration-300 ${
            isLoading
              ? 'bg-stone-300 text-stone-600 cursor-not-allowed'
              : 'bg-[#bfaea6] text-white hover:bg-[#a6988f] shadow-lg hover:shadow-xl'
          }`}
        >
          {isLoading ? (
            <><Loader2 className="w-5 h-5 mr-2 animate-spin" /> 正在生成靈感...</>
          ) : (
            <><Send className="w-4 h-4 mr-2" /> 點擊生成美甲概念</>
          )}
        </button>
        {error && <p className="text-red-600 text-sm mt-3 text-center">{error}</p>}
      </div>

      {/* 輸出結果區 */}
      {inspiration && (
        <div className="bg-[#f5f5f4] p-6 rounded-2xl shadow-inner border border-stone-200 animate-fadeIn">
          <h4 className="font-serif text-lg text-stone-700 mb-4 flex items-center gap-2">
            <Sparkles className="w-4 h-4 text-amber-500 fill-amber-500" />
            設計師概念
          </h4>
          <div 
            className="whitespace-pre-wrap text-stone-700 leading-relaxed text-sm"
            // Use dangerouslySetInnerHTML to correctly render markdown formatting from LLM
            dangerouslySetInnerHTML={{ __html: inspiration.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>').replace(/\n/g, '<br/>') }}
          />
        </div>
      )}
      
      {/* 底部提示 */}
      <div className="text-center pt-4">
          <p className="text-stone-400 text-xs">AI 概念僅供參考，實際施作細節請以預約時與美甲師溝通為準。</p>
      </div>
    </div>
  );
};

// --- Existing Components (No changes needed) ---

// 自定義的手繪風格背景組件
const HandDrawnBackground = () => (
  <div className="fixed inset-0 z-0 pointer-events-none overflow-hidden bg-[#fcf9f6]">
    {/* 模擬手繪色塊 */}
    <div className="absolute top-[-5%] left-[-10%] w-64 h-64 bg-[#e8dccb] rounded-full mix-blend-multiply filter blur-3xl opacity-50 animate-pulse" style={{ animationDuration: '8s' }}></div>
    <div className="absolute top-[20%] right-[-5%] w-72 h-72 bg-[#d8e2dc] rounded-full mix-blend-multiply filter blur-3xl opacity-50 animate-pulse" style={{ animationDuration: '10s', animationDelay: '1s' }}></div>
    <div className="absolute bottom-[-10%] left-[10%] w-80 h-80 bg-[#eaddcf] rounded-full mix-blend-multiply filter blur-3xl opacity-40 animate-pulse" style={{ animationDuration: '12s', animationDelay: '2s' }}></div>
    {/* 紋理噪點 (使用 CSS 模擬紙張質感) */}
    <div className="absolute inset-0 opacity-[0.03]" style={{ backgroundImage: `url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E")` }}></div>
  </div>
);

// 價格列表組件
const PriceList = () => (
  <div className="space-y-8 animate-fadeIn">
    <div className="text-center mb-6">
      <p className="text-stone-500 text-sm">凝膠皆包含修型、保養、基礎加厚</p>
    </div>

    {/* 手部 */}
    <div className="bg-white/60 backdrop-blur-sm p-6 rounded-2xl shadow-sm border border-stone-100">
      <h3 className="text-xl font-serif text-stone-700 mb-4 border-b border-stone-200 pb-2 flex items-center gap-2">
        <span className="w-2 h-6 bg-[#bfaea6] rounded-full"></span>
        手部 Hand
      </h3>
      <ul className="space-y-3 text-stone-600">
        <li className="flex justify-between"><span>透明凝膠</span> <span className="font-medium">$800</span></li>
        <li className="flex justify-between"><span>單色</span> <span className="font-medium">$1000</span></li>
        <li className="flex justify-between"><span>貓眼單色</span> <span className="font-medium">$1200</span></li>
        <li className="text-xs text-stone-400 text-right -mt-2">｜可免費跳一色｜</li>
        
        <li className="flex justify-between pt-2"><span>漸層單色</span> <span className="font-medium">$1350</span></li>
        <li className="flex justify-between"><span>法式</span> <span className="font-medium">$1350</span></li>
        <li className="text-xs text-stone-400 text-right -mt-2">｜含透底色，跳色、特殊色+100/色｜</li>

        <li className="flex justify-between pt-2"><span>帶圖造型款</span> <span className="font-medium">$1380up</span></li>
        <li className="flex justify-between"><span>不挑款A</span> <span className="font-medium">$1000</span></li>
        <li className="flex justify-between"><span>不挑款B</span> <span className="font-medium">$1200</span></li>
      </ul>
      <p className="mt-4 text-sm font-medium text-rose-700 bg-rose-50/50 p-2 rounded-lg text-center">
        鑽飾 / 凹凸 / 特殊造型費用另計
      </p>
    </div>

    {/* 足部 */}
    <div className="bg-white/60 backdrop-blur-sm p-6 rounded-2xl shadow-sm border border-stone-100">
      <h3 className="text-xl font-serif text-stone-700 mb-4 border-b border-stone-200 pb-2 flex items-center gap-2">
        <span className="w-2 h-6 bg-[#9ca89e] rounded-full"></span>
        足部 Foot
      </h3>
      <ul className="space-y-3 text-stone-600">
        <li className="flex justify-between"><span>透明凝膠</span> <span className="font-medium">$1000</span></li>
        <li className="flex justify-between"><span>單色</span> <span className="font-medium">$1200</span></li>
        <li className="flex justify-between"><span>貓眼</span> <span className="font-medium">$1400</span></li>
        <li className="text-xs text-stone-400 text-right -mt-2">｜可免費跳一色｜</li>

        <li className="flex justify-between pt-2"><span>漸層單色</span> <span className="font-medium">$1550</span></li>
        <li className="flex justify-between"><span>法式</span> <span className="font-medium">$1550</span></li>
        <li className="text-xs text-stone-400 text-right -mt-2">｜含透底色，跳色、特殊色+100/色｜</li>

        <li className="flex justify-between pt-2"><span>帶圖造型款</span> <span className="font-medium">$1400up</span></li>
        <li className="flex justify-between"><span>不挑款A</span> <span className="font-medium">$1200</span></li>
        <li className="flex justify-between"><span>不挑款B</span> <span className="font-medium">$1400</span></li>
      </ul>
      <p className="mt-4 text-sm font-medium text-rose-700 bg-rose-50/50 p-2 rounded-lg text-center">
        鑽飾 / 凹凸 / 特殊造型費用另計
      </p>
    </div>

    {/* 其他服務 */}
    <div className="grid grid-cols-1 gap-4">
      <div className="bg-white/60 backdrop-blur-sm p-5 rounded-2xl shadow-sm border border-stone-100">
        <h4 className="font-serif text-stone-700 mb-3 border-l-4 border-[#bfaea6] pl-2">卸甲 Removal</h4>
        <ul className="space-y-2 text-sm text-stone-600">
          <li className="flex justify-between"><span>本店卸甲續作</span> <span>$100</span></li>
          <li className="flex justify-between"><span>他店卸甲續作</span> <span>$300</span></li>
          <li className="flex justify-between"><span>本店純卸甲</span> <span>$400</span></li>
          <li className="flex justify-between"><span>他店純卸甲</span> <span>$800</span></li>
        </ul>
      </div>

      <div className="bg-white/60 backdrop-blur-sm p-5 rounded-2xl shadow-sm border border-stone-100">
        <h4 className="font-serif text-stone-700 mb-3 border-l-4 border-[#9ca89e] pl-2">延甲 Extension</h4>
        <ul className="space-y-2 text-sm text-stone-600">
          <li className="flex justify-between"><span>水晶補斷裂甲</span> <span>$150 / 1指</span></li>
          <li className="flex justify-between"><span>水晶延長</span> <span>$200 / 1指</span></li>
          <li className="flex justify-between"><span>甲膜延長</span> <span>$100 / 1指</span></li>
        </ul>
      </div>
    </div>
  </div>
);

// 預約須知組件
const BookingRules = () => (
  <div className="space-y-6 animate-fadeIn">
    {[
      {
        title: "預約方式",
        icon: "1️⃣",
        content: (
          <div className="space-y-2">
            <p>• 不知道要做什麼？ 👉 可先選🥇傳圖報價</p>
            <p>• 一個時段＝一個項目（手/足）</p>
            <p className="flex flex-col bg-rose-50 p-2 rounded border border-rose-100">
              <span className="text-stone-700">• 若要 手＋足同時施作</span>
              <span className="text-rose-600 font-bold">→ 請選擇「15:30」時段</span>
            </p>
          </div>
        )
      },
      {
        title: "訂金規則",
        icon: "2️⃣",
        content: (
          <ul className="space-y-1">
            <li>• 新客首次預約需匯訂金 $600（可折抵消費）</li>
            <li>• 代替他人預約會直接取消，請本人操作 🙅‍♀️</li>
          </ul>
        )
      },
      {
        title: "到店規範",
        icon: "3️⃣",
        content: (
          <div className="space-y-2">
            <p>• 請準時！±5分鐘抵達最剛好，到門口通知我即可 🫶</p>
            <div className="pl-2 border-l-2 border-stone-300 space-y-2">
              <p><span className="font-medium text-stone-800">遲到 20 分鐘</span><br/>→ 僅能做簡單款(或單色)</p>
              <p><span className="font-medium text-stone-800">遲到 30 分鐘</span><br/>→ 預約取消、訂金沒收或需補償空檔費用 $600，並列入黑名單</p>
            </div>
          </div>
        )
      },
      {
        title: "施作時間",
        icon: "4️⃣",
        content: (
          <ul className="space-y-1">
            <li>• 不論款式難易，施作時間皆為 2–3 小時</li>
            <li>• 請保留充裕時間，避免催促（通常會比預期早完成 🙌）</li>
          </ul>
        )
      },
      {
        title: "款式與色系",
        icon: "5️⃣",
        content: (
          <div className="space-y-2">
             <p>• 預約選擇不挑款<br/>→ 請在備註寫下想要的色系(未備註則由我隨機設計)</p>
             <p>• 施作時會先確認款式與顏色，封層後如需更改<br/><span className="text-rose-600 font-medium">→ 需額外收費</span></p>
          </div>
        )
      },
      {
        title: "取消/放鳥規定",
        icon: "6️⃣",
        content: (
          <div className="space-y-2">
            <p>• 要取消或更改時段 → 請先告知</p>
            <p className="text-rose-600 font-bold">• 未告知封鎖或無故缺席 → 永久黑名單 🚫</p>
          </div>
        )
      }
    ].map((rule, idx) => (
      <div key={idx} className="bg-white/80 backdrop-blur-sm p-5 rounded-2xl shadow-sm border border-stone-100">
        <h3 className="font-bold text-lg text-stone-700 mb-3 flex items-center gap-2">
          <span className="text-2xl">{rule.icon}</span> {rule.title}
        </h3>
        <div className="text-stone-600 text-sm leading-relaxed pl-2">
          {rule.content}
        </div>
      </div>
    ))}
  </div>
);

// 儲值方案組件
const Membership = () => (
  <div className="space-y-6 animate-fadeIn">
    <div className="text-center mb-6">
      <h3 className="text-xl font-serif text-stone-700 flex items-center justify-center gap-2">
        <Star className="w-5 h-5 text-[#bfaea6] fill-current" />
        儲值方案 ＋ 贈送內容
        <Star className="w-5 h-5 text-[#bfaea6] fill-current" />
      </h3>
    </div>

    {/* 小資 */}
    <div className="bg-white/80 backdrop-blur-sm rounded-2xl p-6 border-2 border-dashed border-[#bfaea6] relative overflow-hidden">
      <div className="absolute top-0 right-0 bg-[#bfaea6] text-white text-xs px-3 py-1 rounded-bl-lg font-bold">
        小資方案
      </div>
      <h4 className="text-2xl font-bold text-stone-700 mb-4">✨ 儲值 $3,000</h4>
      <ul className="space-y-2 text-stone-600">
        <li className="flex items-start gap-2">
          <span className="text-[#bfaea6] mt-1">●</span> 送 一次卸甲續作
        </li>
        <li className="flex items-start gap-2">
          <span className="text-[#bfaea6] mt-1">●</span> 加贈 紅利 50 點
        </li>
      </ul>
    </div>

    {/* 推薦 */}
    <div className="bg-gradient-to-br from-[#d8e2dc] to-white/90 backdrop-blur-sm rounded-2xl p-6 shadow-md border border-[#9ca89e] relative transform scale-105 z-10">
      <div className="absolute top-0 right-0 bg-[#9ca89e] text-white text-xs px-4 py-1 rounded-bl-lg font-bold">
        熱門推薦
      </div>
      <h4 className="text-2xl font-bold text-stone-700 mb-4">✨ 儲值 $5,000</h4>
      <ul className="space-y-2 text-stone-700">
        <li className="flex items-start gap-2">
          <span className="text-[#6d8a76] mt-1">●</span> 送 自家卸甲續作免費<br/><span className="text-xs opacity-70">（使用到儲值金額用完為止）</span>
        </li>
        <li className="flex items-start gap-2">
          <span className="text-[#6d8a76] mt-1">●</span> 加贈 紅利 100 點
        </li>
      </ul>
    </div>

    {/* 尊榮 */}
    <div className="bg-white/80 backdrop-blur-sm rounded-2xl p-6 border-2 border-dashed border-[#a68a80] relative">
      <div className="absolute top-0 right-0 bg-[#a68a80] text-white text-xs px-3 py-1 rounded-bl-lg font-bold">
        尊榮方案
      </div>
      <h4 className="text-2xl font-bold text-stone-700 mb-4">✨ 儲值 $10,000</h4>
      <ul className="space-y-2 text-stone-600">
        <li className="flex items-start gap-2">
          <span className="text-[#a68a80] mt-1">●</span> 送 自家卸甲續作免費<br/><span className="text-xs opacity-70">（使用到儲值金額用完為止）</span>
        </li>
        <li className="flex items-start gap-2">
          <span className="text-[#a68a80] mt-1">●</span> 加贈 紅利 500 點
        </li>
      </ul>
    </div>

    {/* 提醒 */}
    <div className="bg-[#f5f5f4] p-5 rounded-xl text-sm text-stone-600 space-y-2 border-l-4 border-stone-400">
      <h5 className="font-bold text-stone-700 mb-2">🌟 活動提醒</h5>
      <p>🔸 紅利點數可折抵消費，當次最高折抵 $150</p>
      <p>🔸 卸甲續作優惠皆限「自家作品」</p>
      <p>🔸 壽星優惠需出示證件</p>
    </div>
  </div>
);

// 預約方式組件
const Contact = () => {
  const links = [
    {
      title: "Line 官方帳號",
      subtitle: "ID: @805ynuvx",
      action: "點擊開啟預約",
      url: "https://lin.ee/7pF2SI1",
      icon: <MessageCircle className="w-8 h-8 text-green-600" />,
      color: "hover:border-green-400 hover:bg-green-50"
    },
    {
      title: "Instagram",
      subtitle: "ROUNAILS",
      action: "點擊開啟",
      url: "https://www.instagram.com/rourou_nails_?igsh=MXBxaHNoNjYyd29lag==",
      icon: <Instagram className="w-8 h-8 text-pink-600" />,
      color: "hover:border-pink-400 hover:bg-pink-50"
    },
    {
      title: "ROUNAILS 棠美學",
      subtitle: "工作室導航",
      action: "點擊開啟地圖",
      url: "https://maps.app.goo.gl/Qi2T6R94paKX6tEi8?g_st=ic",
      icon: <MapPin className="w-8 h-8 text-red-500" />,
      color: "hover:border-red-400 hover:bg-red-50"
    }
  ];

  return (
    <div className="space-y-4 animate-fadeIn">
      <div className="text-center mb-8">
        <h3 className="text-xl text-stone-700 font-serif">歡迎預約諮詢</h3>
        <p className="text-stone-400 text-sm mt-2">請選擇下方連結與我們聯繫</p>
      </div>
      
      {links.map((link, idx) => (
        <a 
          key={idx}
          href={link.url}
          target="_blank"
          rel="noopener noreferrer"
          className={`flex items-center p-4 bg-white/90 backdrop-blur shadow-sm rounded-2xl border border-transparent transition-all duration-300 group ${link.color}`}
        >
          <div className="bg-stone-50 p-3 rounded-full mr-4 group-hover:scale-110 transition-transform">
            {link.icon}
          </div>
          <div className="flex-1">
            <h4 className="font-bold text-stone-800">{link.title}</h4>
            <p className="text-stone-500 text-sm">{link.subtitle}</p>
          </div>
          <div className="text-xs text-stone-400 bg-stone-100 px-2 py-1 rounded-full group-hover:bg-white group-hover:text-stone-600">
            {link.action}
          </div>
        </a>
      ))}

      <div className="mt-8 text-center">
        <div className="inline-block w-16 h-1 bg-stone-200 rounded-full mb-4"></div>
        <p className="text-stone-400 text-xs font-serif">ROUNAILS STUDIO</p>
      </div>
    </div>
  );
};

// 主應用組件
export default function App() {
  const [activeTab, setActiveTab] = useState('price');

  const tabs = [
    { id: 'price', label: '價目表' },
    { id: 'rules', label: '預約須知' },
    { id: 'plan', label: '儲值方案' },
    { id: 'contact', label: '預約方式' },
    { id: 'ai', label: '✨ AI 靈感' }, // New Tab
  ];

  // 渲染當前內容
  const renderContent = () => {
    switch(activeTab) {
      case 'price': return <PriceList />;
      case 'rules': return <BookingRules />;
      case 'plan': return <Membership />;
      case 'contact': return <Contact />;
      case 'ai': return <NailArtInspiration />; // New Component
      default: return <PriceList />;
    }
  };

  return (
    <div className="min-h-screen font-sans text-stone-800 relative selection:bg-[#d8e2dc] selection:text-stone-700">
      {/* 背景 */}
      <HandDrawnBackground />

      {/* 內容容器 (Mobile-first container) */}
      <div className="relative z-10 max-w-md mx-auto min-h-screen flex flex-col shadow-2xl bg-white/30">
        
        {/* Header (標題區域) */}
        <header className="pt-12 pb-6 px-6 text-center bg-white/50 backdrop-blur-md">
          <div className="inline-block p-4 rounded-full border-2 border-[#bfaea6] mb-4 bg-white shadow-sm">
             <h1 className="text-2xl font-serif tracking-widest text-[#8a766e]">ROUNAILS</h1>
          </div>
          <p className="text-stone-500 text-xs tracking-wide uppercase">Nail Art & Care</p>
        </header>

        {/* 黏性導航欄 (Sticky Tabs) */}
        <nav className="sticky top-0 z-50 bg-[#fcf9f6]/95 backdrop-blur-md shadow-sm border-b border-stone-200/50">
          <div className="flex justify-between px-2 overflow-x-auto no-scrollbar">
            {tabs.map((tab) => (
              <button
                key={tab.id}
                onClick={() => {
                  setActiveTab(tab.id);
                  window.scrollTo({ top: 0, behavior: 'smooth' });
                }}
                className={`
                  flex-1 py-4 px-2 text-sm font-medium transition-all duration-300 relative whitespace-nowrap
                  ${activeTab === tab.id 
                    ? 'text-[#8a766e]' 
                    : 'text-stone-400 hover:text-stone-600'}
                `}
              >
                {tab.label}
                {/* 底部指示條 */}
                <span 
                  className={`
                    absolute bottom-0 left-1/2 transform -translate-x-1/2 h-1 rounded-t-full bg-[#bfaea6] transition-all duration-300
                    ${activeTab === tab.id ? 'w-1/2 opacity-100' : 'w-0 opacity-0'}
                  `}
                />
              </button>
            ))}
          </div>
        </nav>

        {/* 主要內容區域 */}
        <main className="flex-1 p-5 pb-40"> {/* pb-40 增加底部空間，防止被阻擋 */}
          {renderContent()}
        </main>
        
        {/* 頁尾版權 (可選) */}
        <footer className="absolute bottom-4 left-0 right-0 text-center text-[10px] text-stone-300 pointer-events-none">
          © ROUNAILS DESIGN
        </footer>

      </div>
      
      {/* CSS 動畫與隱藏滾動條樣式 */}
      <style>{`
        @keyframes fadeIn {
          from { opacity: 0; transform: translateY(10px); }
          to { opacity: 1; transform: translateY(0); }
        }
        .animate-fadeIn {
          animation: fadeIn 0.5s ease-out forwards;
        }
        .no-scrollbar::-webkit-scrollbar {
          display: none;
        }
        .no-scrollbar {
          -ms-overflow-style: none;
          scrollbar-width: none;
        }
      `}</style>
    </div>
  );
}
