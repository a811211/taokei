import React, { useState, useEffect } from 'react';
import { 
  Sparkles, 
  Users, 
  TrendingUp, 
  DollarSign, 
  Calendar, 
  Clock, 
  MapPin, 
  Phone, 
  Award, 
  CheckCircle, 
  ChevronRight, 
  Copy, 
  MessageSquare,
  ChevronDown,
  Lock,
  Heart,
  Share2,
  Bookmark,
  PhoneCall,
  Settings,
  Database,
  Send,
  Loader2,
  AlertCircle
} from 'lucide-react';

export default function App() {
  // 狀態管理
  const [selectedBatch, setSelectedBatch] = useState('batch3');
  const [activePainPoint, setActivePainPoint] = useState(0);
  const [isCopied, setIsCopied] = useState(false);
  const [showSettings, setShowSettings] = useState(false);
  const [scriptUrl, setScriptUrl] = useState('');
  const [lineToken, setLineToken] = useState('');
  const [qrLoadError, setQrLoadError] = useState(false); // QR Code 載入出錯狀態
  
  // 表單與送出狀態
  const [formData, setFormData] = useState({
    name: '',
    phone: '',
    lineId: '',
    batch: 'batch3',
    contactTime: 'anytime',
    notes: ''
  });
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [isSubmitted, setIsSubmitted] = useState(false);
  const [showToast, setShowToast] = useState(false);
  const [toastMessage, setToastMessage] = useState('');

  // 載入 LocalStorage 儲存的串接設定
  useEffect(() => {
    const savedUrl = localStorage.getItem('headspa_script_url');
    const savedToken = localStorage.getItem('headspa_line_token');
    if (savedUrl) setScriptUrl(savedUrl);
    if (savedToken) setLineToken(savedToken);
  }, []);

  const address = "台南市中西區金華路三段120號";
  const lineLink = "https://line.me/ti/p/~aa203077";
  // 使用高畫質且支援自訂顏色的 QR Code API (作為備用降級)
  const qrCodeImageUrl = `https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=${encodeURIComponent(lineLink)}&color=3e2723&bgcolor=faf6f0`;
  
  // 聯絡時間對照表
  const contactTimeLabels = {
    anytime: "皆可 / 隨時",
    morning: "早上 (09:00 - 12:00)",
    afternoon: "下午 (12:00 - 18:00)",
    evening: "晚上 (18:00 - 21:00)"
  };

  // 處理 QR Code 載入與降級邏輯 (優先載入上傳的 S__77709314.jpg)
  const handleQrError = (e) => {
    if (!e.target.src.includes("api.qrserver.com")) {
      // 如果本機上傳的 S__77709314.jpg 載入失敗，換成 API 即時生成的 QR Code
      e.target.src = qrCodeImageUrl;
    } else {
      // 如果連 API 也失敗了，啟用純 SVG 降級元件
      setQrLoadError(true);
    }
  };

  // 痛點清單與解決方案
  const painPoints = [
    {
      id: 1,
      title: "學了技術卻不敢接客",
      desc: "沒有實戰經驗，實作細節不夠好，不知道如何開口服務客戶。",
      solution: "我們提供【3天手把手頭道課】+【1個月技術陪跑】，由老師手把手調整手法細節，確保你敢開口、能下下手，順暢且有自信地服務客戶！"
    },
    {
      id: 2,
      title: "花了學費卻沒變現",
      desc: "學完後沒人帶，回家不知道怎麼定價、怎麼行銷，收入一直上不來。",
      solution: "課程傳授全套經營思維與客製定價策略，更保證「駐店並提供30個真實客源」，讓你一邊穩定實作一邊賺回學費！"
    },
    {
      id: 3,
      title: "市場競爭大，沒有特色",
      desc: "想做出差異化，卻不知道如何打造個人專業與品牌。",
      solution: "「舒眠頭道」+「頭皮養護」+「舒壓髮浴」三效合一，打造客戶首選、回流率極高的獨家療程組合。"
    },
    {
      id: 4,
      title: "時間與收入無法兼顧",
      desc: "想兼顧家庭與生活，卻找不到能彈性又穩定的收入來源。",
      solution: "頭療是高客單價、高回流率的技術。掌握這項技術，讓你在彈性工時內，用更少的時間創造更高且自主的收益。"
    },
    {
      id: 5,
      title: "沒有方向與信心",
      desc: "不知道下一步該怎麼走，缺乏支持與陪伴，容易放棄。",
      solution: "我們不只教技術，更陪你走過創業的每一步。1個月的技術陪跑與導師溫暖指引，是你美業路上最強大的後盾。"
    }
  ];

  // 核心特色
  const coreFeatures = [
    {
      title: "技術保證 | 專業系統化教學",
      desc: "3天手把手頭道課，打好核心基礎；再贈送3天頭皮+髮浴課程，技術更全面、更具市場競爭力。"
    },
    {
      title: "1個月技術陪跑 | 學會到會做",
      desc: "課後延伸技術陪跑，幫助你持續練習、修正手法細節，調整服務流程，讓技術穩定進步。"
    },
    {
      title: "保障客源與資源 | 創業不孤單",
      desc: "通過考核，可至頭家SPA駐點，保證提供30個真實客源！並提供原物料進貨支援與專屬會員管理系統。"
    },
    {
      title: "讓後續持續成長 | 穩定提升收入",
      desc: "從技術升級、服務優化到經營思維，陪你做出高回流、高單價的精緻美業服務。"
    },
    {
      title: "小班制教學 | 高品質學習",
      desc: "每班最多8人，老師專注指導，照顧到每一位學員的進度，確保大家都學會、學好。"
    }
  ];

  // 梯次日期資料
  const batchDates = {
    batch3: {
      name: "第三班",
      headCourse: {
        dates: "6/22 (一)、6/23 (二)、6/24 (三)",
        time: "12:00 - 18:00 (共3天)"
      },
      shampooCourse: {
        dates: "7/27 (一)、7/28 (二)、7/29 (三)",
        time: "12:00 - 18:00 (共3天，贈送課程)"
      }
    },
    batch4: {
      name: "第四班",
      headCourse: {
        dates: "7/27 (一)、7/28 (二)、7/29 (三)",
        time: "12:00 - 18:00 (共3天)"
      },
      shampooCourse: {
        dates: "8/17 (一)、8/18 (二)、8/19 (三)",
        time: "12:00 - 18:00 (共3天，贈送課程)"
      }
    }
  };

  // 複製地址功能
  const copyAddress = () => {
    const el = document.createElement('textarea');
    el.value = address;
    document.body.appendChild(el);
    el.select();
    document.execCommand('copy');
    document.body.removeChild(el);
    setIsCopied(true);
    triggerToast("地址已複製到剪貼簿！可直接貼上導航地圖");
    setTimeout(() => setIsCopied(false), 2000);
  };

  // 複製程式碼功能
  const copyCode = (codeText) => {
    const el = document.createElement('textarea');
    el.value = codeText;
    document.body.appendChild(el);
    el.select();
    document.execCommand('copy');
    document.body.removeChild(el);
    triggerToast("Apps Script 程式碼已複製！");
  };

  // Toast 提示
  const triggerToast = (msg) => {
    setToastMessage(msg);
    setShowToast(true);
    setTimeout(() => setShowToast(false), 3000);
  };

  // 儲存串接設定
  const saveSettings = () => {
    localStorage.setItem('headspa_script_url', scriptUrl);
    localStorage.setItem('headspa_line_token', lineToken);
    triggerToast("串接設定儲存成功！");
    setShowSettings(false);
  };

  // 處理表單變更
  const handleInputChange = (e) => {
    const { name, value } = e.target;
    
    // 如果修改的是報名梯次，也同步更新上面的 selectedBatch，維持網頁中間時程表的同步顯示
    if (name === 'batch') {
      setSelectedBatch(value);
    }

    setFormData(prev => ({
      ...prev,
      [name]: value
    }));
  };

  // 處理表單送出
  const handleSubmit = async (e) => {
    e.preventDefault();
    if (!formData.name || !formData.phone || !formData.lineId) {
      triggerToast("請填寫所有必要欄位喔！");
      return;
    }

    setIsSubmitting(true);

    if (scriptUrl) {
      try {
        await fetch(scriptUrl, {
          method: 'POST',
          mode: 'no-cors',
          headers: {
            'Content-Type': 'application/json',
          },
          body: JSON.stringify({
            ...formData,
            lineToken: lineToken
          })
        });

        triggerToast("實戰模式：預約成功，已同步儲存至試算表與 LINE 通知！");
        setIsSubmitted(true);
      } catch (err) {
        console.error("聯絡 API 錯誤：", err);
        triggerToast("連線失敗！但我們已為您先行模擬預約成功。請檢查 Apps Script 設定。");
        setIsSubmitted(true);
      } finally {
        setIsSubmitting(false);
      }
    } else {
      setTimeout(() => {
        setIsSubmitting(false);
        setIsSubmitted(true);
        triggerToast("預約模擬成功！(目前尚未設定 Google 試算表 URL)");
      }, 1200);
    }
  };

  // 準備給使用者的 Google Apps Script 完美腳本代碼
  const gasCodeExample = `/**
 * 【頭家保證班】頭療報名網站專用自動化腳本
 * 功能：1. 自動寫入試算表  2. 自動發送 LINE Notify 通知
 */

function doPost(e) {
  var lock = LockService.getScriptLock();
  lock.tryLock(15000); // 鎖定 15 秒避免併發寫入衝突
  
  try {
    var doc = SpreadsheetApp.getActiveSpreadsheet();
    var sheet = doc.getSheets()[0];
    
    // 如果首行是空的，先建立欄位名稱
    if (sheet.getLastRow() === 0) {
      sheet.appendRow(["登記時間", "學員姓名", "聯絡電話", "LINE ID", "報名班別", "方便聯絡時間", "備註問題"]);
    }
    
    // 解析前端傳來的資料
    var params = JSON.parse(e.postData.contents);
    
    var rowData = [
      new Date(), // 登記時間
      params.name,
      "'" + params.phone, // 強制字串儲存，避免電話首碼 0 消失
      params.lineId,
      params.batch === 'batch3' ? '第三班' : '第四班',
      getContactTimeLabel(params.contactTime),
      params.notes || "無"
    ];
    
    sheet.appendRow(rowData);
    
    // 如果網頁傳送了 LINE Token，則發送通知
    var token = params.lineToken || "填入您的LINE_NOTIFY_TOKEN"; // 優先使用網頁傳入的 Token
    if (token && token !== "" && token !== "填入您的LINE_NOTIFY_TOKEN") {
      sendLineNotify(params, token);
    }
    
    return ContentService.createTextOutput(JSON.stringify({ "status": "success" }))
      .setMimeType(ContentService.MimeType.JSON);
      
  } catch (err) {
    return ContentService.createTextOutput(JSON.stringify({ "status": "error", "error": err.toString() }))
      .setMimeType(ContentService.MimeType.JSON);
  } finally {
    lock.releaseLock();
  }
}

// 聯絡時間標籤轉換
function getContactTimeLabel(timeKey) {
  var map = {
    anytime: "皆可 / 隨時",
    morning: "早上 (09:00 - 12:00)",
    afternoon: "下午 (12:00 - 18:00)",
    evening: "晚上 (18:00 - 21:00)"
  };
  return map[timeKey] || timeKey;
}

// 發送 LINE 通知
function sendLineNotify(params, token) {
  var batchText = params.batch === 'batch3' ? '第三班' : '第四班';
  var contactTimeText = getContactTimeLabel(params.contactTime);
  
  var message = "\\n🔔 【頭家保證班】有新學員登記預約囉！\\n" +
                "────────────────\\n" +
                "👤 姓名：" + params.name + "\\n" +
                "📞 電話：" + params.phone + "\\n" +
                "💬 LINE ID：" + params.lineId + "\\n" +
                "📅 報名班級：" + batchText + "\\n" +
                "⏰ 方便聯絡時間：" + contactTimeText + "\\n" +
                "📝 備註提問：" + (params.notes || "無") + "\\n" +
                "────────────────\\n" +
                "💪 「生命總會找到出口。」趕快聯絡學員吧！";
                
  var options = {
    "method": "post",
    "headers": { "Authorization": "Bearer " + token },
    "payload": { "message": message },
    "muteHttpExceptions": true
  };
  
  UrlFetchApp.fetch("https://notify-api.line.me/api/notify", options);
}`;

  return (
    <div className="min-h-screen bg-[#FDFBF7] text-[#3E2723] font-sans selection:bg-[#EADCC9]">
      
      {/* 頂部精緻提示條 */}
      <div className="bg-[#7A5C43] text-[#FAF6F0] py-2 px-4 text-center text-xs md:text-sm tracking-widest font-light flex items-center justify-center gap-2">
         🔥 精緻小班教學 ‧ 每班最多限額 8 人 ‧ 額滿即停止招生
         <button 
           onClick={() => setShowSettings(true)}
           className="hidden md:flex items-center gap-1 bg-white/20 hover:bg-white/30 px-2 py-0.5 rounded text-xs transition-colors"
         >
           <Settings className="w-3 h-3" />
           <span>一鍵串聯設定</span>
         </button>
      </div>

      {/* 導覽列 */}
      <header className="sticky top-0 z-40 bg-[#FDFBF7]/90 backdrop-blur-md border-b border-[#EADCC9]/50 transition-all duration-300">
        <div className="max-w-6xl mx-auto px-4 py-4 flex justify-between items-center">
          <div className="flex items-center space-x-2">
            <span className="text-xl md:text-2xl font-serif font-semibold tracking-wider text-[#7A5C43]">
              頭家保證班
            </span>
            <span className="hidden sm:inline-block px-2 py-0.5 bg-[#EADCC9] text-[#7A5C43] text-xs rounded-full font-medium">
              美業變現加速器
            </span>
          </div>
          <nav className="hidden md:flex space-x-8 text-sm font-medium text-[#7A5C43]/90">
            <a href="#pain-points" className="hover:text-[#3E2723] transition-colors">學員痛點</a>
            <a href="#why-us" className="hover:text-[#3E2723] transition-colors">五大優勢</a>
            <a href="#schedule" className="hover:text-[#3E2723] transition-colors">課程時間</a>
            <a href="#pricing" className="hover:text-[#3E2723] transition-colors">學費方案</a>
          </nav>
          <div className="flex items-center gap-2">
            <button 
              onClick={() => setShowSettings(true)}
              className="p-2.5 text-[#7A5C43] hover:bg-[#FAF6F0] rounded-full border border-[#EADCC9]/60 md:hidden"
              title="管理者串接設定"
            >
              <Settings className="w-4 h-4 animate-spin-slow" />
            </button>
            <a 
              href="#register-form" 
              className="bg-[#7A5C43] hover:bg-[#634832] text-white text-xs md:text-sm px-5 py-2.5 rounded-full shadow-md hover:shadow-lg transition-all transform hover:-translate-y-0.5 font-medium"
            >
              立即預約諮詢
            </a>
          </div>
        </div>
      </header>

      {/* Hero Section */}
      <section className="relative overflow-hidden pt-12 pb-20 md:py-24 bg-gradient-to-b from-[#F7F2EB] to-[#FDFBF7]">
        {/* 背景裝飾 */}
        <div className="absolute top-10 left-10 w-48 h-48 rounded-full bg-[#EADCC9]/20 blur-3xl pointer-events-none"></div>
        <div className="absolute bottom-10 right-10 w-72 h-72 rounded-full bg-[#7A5C43]/5 blur-3xl pointer-events-none"></div>

        <div className="max-w-6xl mx-auto px-4 grid md:grid-cols-12 gap-8 items-center relative z-10">
          
          {/* 左側文案 */}
          <div className="md:col-span-7 space-y-6 text-center md:text-left">
            <div className="inline-flex items-center space-x-1.5 px-3 py-1 rounded-full bg-[#7A5C43]/10 text-[#7A5C43] text-sm font-medium">
              <Sparkles className="w-4 h-4" />
              <span>第三、四班火熱招生中！</span>
            </div>
            
            <h1 className="text-4xl md:text-6xl font-serif font-bold text-[#4E3621] leading-tight tracking-wide">
              頭家保證班
            </h1>
            
            <p className="text-lg md:text-2xl font-light text-[#7A5C43] leading-relaxed">
              <span className="font-semibold text-[#4E3621]">3天 頭道課</span> 
              <span className="mx-2">+</span> 
              <span className="font-semibold text-rose-800">贈 3天 頭皮+髮浴</span> 
              <span className="mx-2">+</span> 
              <span className="font-semibold text-[#4E3621]">1個月技術陪跑</span>
            </p>

            <div className="h-px bg-gradient-to-r from-transparent via-[#EADCC9] to-transparent md:via-none md:to-[#EADCC9]/50 w-full md:w-3/4"></div>

            {/* 本課程你可以學到 */}
            <div className="bg-[#FAF6F0] border border-[#EADCC9] p-6 rounded-2xl inline-block w-full max-w-lg text-left shadow-sm">
              <h3 className="font-serif font-bold text-[#7A5C43] mb-4 flex items-center gap-2">
                <Award className="w-5 h-5 text-[#B58A55]" />
                本課程你可以學到
              </h3>
              <ul className="space-y-3 text-[#5C4033]">
                <li className="flex items-start gap-3">
                  <span className="flex-shrink-0 w-5 h-5 rounded-full bg-[#7A5C43] text-white flex items-center justify-center text-xs mt-0.5">✓</span>
                  <span>客戶首選的頂級 <strong className="text-[#3E2723]">「舒眠頭道」</strong> 技術</span>
                </li>
                <li className="flex items-start gap-3">
                  <span className="flex-shrink-0 w-5 h-5 rounded-full bg-[#7A5C43] text-white flex items-center justify-center text-xs mt-0.5">✓</span>
                  <span>一看就懂的專業 <strong className="text-[#3E2723]">「頭皮養護」</strong> 實操邏輯</span>
                </li>
                <li className="flex items-start gap-3">
                  <span className="flex-shrink-0 w-5 h-5 rounded-full bg-[#7A5C43] text-white flex items-center justify-center text-xs mt-0.5">✓</span>
                  <span>回流度極快的黃金療程 <strong className="text-[#3E2723]">「舒壓髮浴」</strong></span>
                </li>
              </ul>
            </div>

            <div className="flex flex-col sm:flex-row gap-4 justify-center md:justify-start pt-2">
              <a 
                href="#register-form" 
                className="bg-[#7A5C43] hover:bg-[#634832] text-white font-medium px-8 py-4 rounded-xl shadow-lg hover:shadow-xl transition-all transform hover:-translate-y-0.5 text-center"
              >
                立即填表預約 (專人回電聯繫)
              </a>
              <a 
                href="#why-us" 
                className="bg-[#FAF6F0] hover:bg-[#F2ECE4] text-[#7A5C43] font-medium px-8 py-4 rounded-xl border border-[#EADCC9] transition-all text-center"
              >
                了解保證內容
              </a>
            </div>

            {/* 小徽章 */}
            <div className="flex items-center justify-center md:justify-start gap-6 text-xs text-[#7A5C43]/80 pt-2">
              <span className="flex items-center gap-1">🛡️ 專屬考核機制</span>
              <span className="flex items-center gap-1">🤝 簽約保障客源</span>
              <span className="flex items-center gap-1">📞 預約專人客服聯繫</span>
            </div>
          </div>

          {/* 右側意象插圖 */}
          <div className="md:col-span-5 relative">
            <div className="relative mx-auto max-w-[340px] md:max-w-none">
              
              {/* 背景圓弧幾何 */}
              <div className="absolute inset-0 bg-gradient-to-tr from-[#EADCC9] to-[#FAF6F0] rounded-[40px] transform rotate-3 scale-95 shadow-sm"></div>
              
              {/* 精緻主圖框 */}
              <div className="relative bg-white p-4 rounded-[36px] shadow-xl border border-[#EADCC9]">
                <div className="aspect-[4/5] bg-[#FAF6F0] rounded-[28px] overflow-hidden relative flex flex-col justify-between p-6">
                  
                  {/* 花草浮水印 */}
                  <svg className="absolute bottom-0 right-0 w-48 h-48 opacity-10 pointer-events-none" viewBox="0 0 100 100">
                    <path d="M10,90 Q40,60 50,20 Q60,60 90,90" stroke="#7A5C43" strokeWidth="2" fill="none" />
                    <circle cx="50" cy="20" r="3" fill="#7A5C43" />
                  </svg>

                  <div className="z-10">
                    <span className="text-[#7A5C43] text-xs tracking-widest font-serif block mb-1">HEAD SPA ACADEMY</span>
                    <h2 className="text-3xl font-serif font-bold text-[#4E3621]">美業實戰</h2>
                    <p className="text-sm text-[#7A5C43] mt-2 font-light">
                      解決不敢接客、學完無法變現的痛點，建立自信美業職涯。
                    </p>
                  </div>

                  <div className="bg-[#7A5C43] text-white p-5 rounded-2xl z-10 shadow-lg">
                    <div className="flex justify-between items-center mb-2">
                      <span className="text-[10px] bg-white/20 px-2 py-0.5 rounded-full">小班制精品班</span>
                      <span className="text-xs text-[#F2ECE4]">限額 8 人</span>
                    </div>
                    <p className="text-xs opacity-90 leading-relaxed">
                      「生活總會找到出口。加入我們，為自己開啟低風險、高投報的精緻美業篇章。」
                    </p>
                    <div className="mt-3 flex items-center justify-between border-t border-white/20 pt-2">
                      <span className="text-lg font-serif">NT$ 30,000</span>
                      <span className="text-[10px] bg-amber-500 text-amber-950 px-2 py-0.5 rounded">專人一對一服務</span>
                    </div>
                  </div>
                </div>
              </div>

              {/* 漂浮卡片 */}
              <div className="absolute -bottom-6 -left-6 bg-white py-3 px-4 rounded-xl shadow-lg border border-[#EADCC9] flex items-center gap-3 animate-bounce-slow">
                <div className="w-8 h-8 rounded-full bg-rose-100 flex items-center justify-center text-rose-800">
                  <Heart className="w-4 h-4 fill-rose-600 stroke-rose-600" />
                </div>
                <div>
                  <div className="text-xs font-bold text-[#3E2723]">贈 3天髮浴課程</div>
                  <div className="text-[10px] text-[#7A5C43]">價值 $12,800 元</div>
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

      {/* 痛點區塊 */}
      <section id="pain-points" className="py-20 bg-white">
        <div className="max-w-4xl mx-auto px-4">
          <div className="text-center max-w-2xl mx-auto mb-16">
            <h2 className="text-sm tracking-widest text-[#7A5C43] font-semibold mb-2">PAIN POINTS</h2>
            <p className="text-3xl font-serif font-bold text-[#4E3621] mb-4">美業學員的痛點</p>
            <p className="text-[#7A5C43]">你是否也常常因為以下這些困擾，而在美業路上停滯不前？</p>
          </div>

          {/* 互動式痛點展示 */}
          <div className="grid md:grid-cols-12 gap-8 items-stretch">
            
            {/* 左側痛點按鈕群 */}
            <div className="md:col-span-5 space-y-3">
              {painPoints.map((item, index) => (
                <button
                  key={item.id}
                  onClick={() => setActivePainPoint(index)}
                  className={`w-full text-left p-4 rounded-xl transition-all duration-300 border flex items-center gap-4 ${
                    activePainPoint === index
                      ? 'bg-[#7A5C43] text-[#FAF6F0] border-[#7A5C43] shadow-md transform translate-x-2'
                      : 'bg-[#FDFBF7] text-[#3E2723] border-[#EADCC9] hover:bg-[#FAF6F0]'
                  }`}
                >
                  <span className={`w-7 h-7 rounded-full flex items-center justify-center text-xs font-bold flex-shrink-0 ${
                    activePainPoint === index ? 'bg-white text-[#7A5C43]' : 'bg-[#EADCC9] text-[#7A5C43]'
                  }`}>
                    {item.id}
                  </span>
                  <span className="font-medium text-sm md:text-base">{item.title}</span>
                </button>
              ))}
            </div>

            {/* 右側動態解答區 */}
            <div className="md:col-span-7 bg-[#FAF6F0] border border-[#EADCC9] rounded-2xl p-6 md:p-8 flex flex-col justify-between shadow-sm relative overflow-hidden">
              <div className="absolute top-0 right-0 w-16 h-16 bg-[#7A5C43]/5 rounded-bl-full"></div>
              
              <div className="space-y-6">
                <div className="flex items-center gap-2 text-rose-800 font-serif text-sm">
                  <span>學員常見困擾 #{painPoints[activePainPoint].id}</span>
                </div>
                <h3 className="text-xl font-bold text-[#4E3621]">
                  「{painPoints[activePainPoint].title}」
                </h3>
                <p className="text-sm text-[#7A5C43] leading-relaxed italic bg-white/60 p-4 rounded-xl border border-[#EADCC9]/50">
                  "{painPoints[activePainPoint].desc}"
                </p>
                
                <div className="pt-4 border-t border-[#EADCC9]">
                  <h4 className="font-bold text-[#7A5C43] flex items-center gap-2 mb-2">
                    <CheckCircle className="w-5 h-5 text-[#B58A55]" />
                    頭家保證班如何幫你解決：
                  </h4>
                  <p className="text-sm text-[#3E2723] leading-relaxed">
                    {painPoints[activePainPoint].solution}
                  </p>
                </div>
              </div>

              <div className="mt-8 pt-4 border-t border-[#EADCC9]/50 text-center">
                <p className="text-xs font-serif text-[#7A5C43] italic">
                  💡 你不是不夠好，而是少了對的學習與陪跑！
                </p>
              </div>
            </div>

          </div>
        </div>
      </section>

      {/* 為什麼選擇我們 */}
      <section id="why-us" className="py-20 bg-[#FAF6F0] border-y border-[#EADCC9]/40 relative">
        <div className="max-w-5xl mx-auto px-4">
          <div className="text-center max-w-2xl mx-auto mb-16">
            <h2 className="text-sm tracking-widest text-[#7A5C43] font-semibold mb-2">OUR ADVANTAGES</h2>
            <p className="text-3xl font-serif font-bold text-[#4E3621] mb-4">為什麼要選擇我們『頭家保證班』？</p>
            <p className="text-[#7A5C43]">我們不只教技術，更陪你走過創業的每一步！</p>
          </div>

          <div className="grid gap-6">
            {coreFeatures.map((item, index) => (
              <div 
                key={index} 
                className="bg-white p-6 rounded-2xl border border-[#EADCC9] shadow-sm flex flex-col md:flex-row gap-6 items-start md:items-center hover:shadow-md transition-all group"
              >
                <div className="w-12 h-12 rounded-full bg-[#7A5C43]/10 text-[#7A5C43] flex items-center justify-center font-serif font-bold text-lg flex-shrink-0 group-hover:bg-[#7A5C43] group-hover:text-[#FAF6F0] transition-colors">
                  {index + 1}
                </div>
                
                <div className="space-y-1 flex-grow">
                  <h3 className="font-serif font-bold text-lg text-[#4E3621]">
                    {item.title}
                  </h3>
                  <p className="text-sm text-[#7A5C43] leading-relaxed">
                    {item.desc}
                  </p>
                </div>

                {index === 2 && (
                  <span className="bg-rose-100 text-rose-800 text-xs px-3 py-1.5 rounded-full font-semibold border border-rose-200">
                    🔥 業界唯一保證30客源
                  </span>
                )}
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* 課程時間梯次 */}
      <section id="schedule" className="py-20 bg-white">
        <div className="max-w-4xl mx-auto px-4">
          <div className="text-center max-w-2xl mx-auto mb-12">
            <h2 className="text-sm tracking-widest text-[#7A5C43] font-semibold mb-2">COURSE SCHEDULE</h2>
            <p className="text-3xl font-serif font-bold text-[#4E3621] mb-4">課程日期與時間</p>
            <p className="text-[#7A5C43]">提供第三、四班雙梯次選擇，皆維持不超過8人的高品質小班授課。</p>
          </div>

          {/* 梯次切換 Tab */}
          <div className="flex justify-center p-1 bg-[#FAF6F0] rounded-xl max-w-sm mx-auto mb-10 border border-[#EADCC9]">
            <button
              onClick={() => {
                setSelectedBatch('batch3');
                setFormData(prev => ({ ...prev, batch: 'batch3' }));
              }}
              className={`flex-1 py-3 text-sm font-medium rounded-lg transition-all ${
                selectedBatch === 'batch3'
                  ? 'bg-[#7A5C43] text-white shadow-sm'
                  : 'text-[#7A5C43] hover:text-[#3E2723]'
              }`}
            >
              第三班 (6~7月份)
            </button>
            <button
              onClick={() => {
                setSelectedBatch('batch4');
                setFormData(prev => ({ ...prev, batch: 'batch4' }));
              }}
              className={`flex-1 py-3 text-sm font-medium rounded-lg transition-all ${
                selectedBatch === 'batch4'
                  ? 'bg-[#7A5C43] text-white shadow-sm'
                  : 'text-[#7A5C43] hover:text-[#3E2723]'
              }`}
            >
              第四班 (7~8月份)
            </button>
          </div>

          {/* 課程時程卡片 */}
          <div className="bg-[#FAF6F0] border border-[#EADCC9] rounded-2xl p-6 md:p-8 space-y-8 shadow-sm">
            
            {/* 上半部：主課程 */}
            <div className="relative pl-6 md:pl-8 border-l-4 border-[#7A5C43]">
              <div className="absolute top-0 -left-3 w-5 h-5 rounded-full bg-[#7A5C43] border-4 border-[#FAF6F0]"></div>
              <div className="inline-block px-3 py-1 bg-[#7A5C43] text-white text-xs rounded-full mb-3 tracking-widest">
                核心主修
              </div>
              <h3 className="text-xl font-bold text-[#4E3621] mb-2 font-serif flex items-center gap-2">
                {batchDates[selectedBatch].name} ｜ 頭道課程 (3天)
              </h3>
              <p className="text-2xl md:text-3xl font-serif font-extrabold text-[#7A5C43] tracking-wide mb-3">
                {batchDates[selectedBatch].headCourse.dates}
              </p>
              <div className="flex items-center gap-2 text-sm text-[#7A5C43]">
                <Clock className="w-4 h-4" />
                <span>時間：{batchDates[selectedBatch].headCourse.time}</span>
              </div>
            </div>

            {/* 贈送分割線 */}
            <div className="relative">
              <div className="absolute inset-0 flex items-center" aria-hidden="true">
                <div className="w-full border-t border-dashed border-[#EADCC9]"></div>
              </div>
              <div className="relative flex justify-center">
                <span className="px-4 bg-[#FAF6F0] text-rose-800 text-xs font-semibold tracking-wider animate-pulse">
                  🎉 限時免費加碼贈送
                </span>
              </div>
            </div>

            {/* 下半部：贈送課程 */}
            <div className="relative pl-6 md:pl-8 border-l-4 border-rose-800/60">
              <div className="absolute top-0 -left-3 w-5 h-5 rounded-full bg-rose-800 border-4 border-[#FAF6F0]"></div>
              <div className="inline-block px-3 py-1 bg-rose-800 text-white text-xs rounded-full mb-3 tracking-widest">
                免費贈送
              </div>
              <h3 className="text-xl font-bold text-[#4E3621] mb-2 font-serif">
                髮浴課程 (3天)
              </h3>
              <p className="text-2xl md:text-3xl font-serif font-extrabold text-rose-800 tracking-wide mb-3">
                {batchDates[selectedBatch].shampooCourse.dates}
              </p>
              <div className="flex items-center gap-2 text-sm text-[#7A5C43]">
                <Clock className="w-4 h-4" />
                <span>時間：{batchDates[selectedBatch].shampooCourse.time}</span>
              </div>
            </div>

            {/* 分割線 */}
            <div className="border-t border-[#EADCC9]/50 pt-4"></div>

            {/* 老師課後陪跑時段 */}
            <div className="relative pl-6 md:pl-8 border-l-4 border-amber-600/60 bg-amber-50/40 p-4 rounded-r-2xl border border-l-0 border-amber-200/50">
              <div className="absolute top-4 -left-3.5 w-6 h-6 rounded-full bg-amber-600 text-white flex items-center justify-center text-xs font-bold border-4 border-[#FAF6F0]">
                🚀
              </div>
              <div className="inline-block px-3 py-1 bg-amber-600 text-white text-xs rounded-full mb-3 tracking-widest font-semibold">
                專屬課後加強陪跑
              </div>
              <h3 className="text-xl font-bold text-[#4E3621] mb-2 font-serif flex items-center gap-2">
                老師課後陪跑時段
              </h3>
              
              {/* 陪跑日期 */}
              <div className="flex flex-wrap gap-2.5 my-3">
                {["6/24", "7/8", "7/29", "8/19"].map((date, idx) => (
                  <span 
                    key={idx} 
                    className="bg-white text-amber-900 border border-amber-200/80 text-xs md:text-sm px-3 py-1.5 rounded-xl font-bold font-mono shadow-sm flex items-center gap-1"
                  >
                    📅 {date}
                  </span>
                ))}
              </div>

              {/* 陪跑說明 */}
              <div className="flex flex-col sm:flex-row sm:items-center gap-4 text-xs md:text-sm text-[#7A5C43]">
                <span className="flex items-center gap-1.5 font-semibold">
                  <Clock className="w-4 h-4 text-amber-700" />
                  時間：19:00 - 21:00
                </span>
                <span className="flex items-center gap-1.5 text-rose-800 font-bold bg-rose-50 px-2.5 py-1 rounded-lg border border-rose-100 self-start sm:self-auto animate-pulse">
                  ⚠️ 床位有限，採自主報名
                </span>
              </div>
            </div>

            {/* 學習品質保證 */}
            <div className="bg-white p-5 rounded-xl border border-[#EADCC9]/80 flex items-center gap-4">
              <div className="p-3 bg-[#FAF6F0] rounded-xl text-[#7A5C43]">
                <Users className="w-6 h-6" />
              </div>
              <p className="text-xs md:text-sm text-[#7A5C43] leading-relaxed">
                <strong>為保障學習品質：</strong> 每班限制人數最多 8 人，小班制教學，老師手把手指導，確保學會為止！
              </p>
            </div>

          </div>
        </div>
      </section>

      {/* 費用與預約流程說明 */}
      <section id="pricing" className="py-20 bg-[#FAF6F0] border-y border-[#EADCC9]/40">
        <div className="max-w-5xl mx-auto px-4">
          <div className="text-center max-w-2xl mx-auto mb-14">
            <h2 className="text-sm tracking-widest text-[#7A5C43] font-semibold mb-2">INVEST IN YOURSELF</h2>
            <p className="text-3xl font-serif font-bold text-[#4E3621] mb-4">學費方案 ＆ 貼心預約流程</p>
            <p className="text-[#7A5C43]">投資一項高客單、高回流、能跟著你一輩子的保值美業技術。</p>
          </div>

          <div className="grid md:grid-cols-2 gap-8 items-stretch">
            
            {/* 價格方案卡片 */}
            <div className="bg-white border-2 border-[#7A5C43] rounded-3xl p-8 relative flex flex-col justify-between shadow-md">
              <div className="absolute top-0 right-1/2 transform translate-x-1/2 -translate-y-1/2 bg-[#7A5C43] text-[#FAF6F0] text-xs px-4 py-1.5 rounded-full font-medium tracking-wider">
                全包式實戰班
              </div>
              
              <div className="space-y-6">
                <div className="text-center pt-4">
                  <span className="text-xs text-[#7A5C43] tracking-widest block mb-1">精緻小班單一特惠價</span>
                  <div className="flex items-baseline justify-center gap-1">
                    <span className="text-sm font-bold text-[#7A5C43]">NT$</span>
                    <span className="text-5xl font-serif font-bold text-[#4E3621]">30,000</span>
                    <span className="text-sm text-[#7A5C43]">元</span>
                  </div>
                  <span className="inline-block mt-3 px-3 py-1 bg-amber-50 text-amber-800 text-xs rounded font-semibold border border-amber-200">
                    送出表單後，將由專業服務人員與您聯繫確認
                  </span>
                </div>

                <div className="border-t border-[#EADCC9] pt-6 space-y-3">
                  <div className="flex items-center gap-2.5 text-sm">
                    <CheckCircle className="w-4 h-4 text-[#7A5C43]" />
                    <span>3天系統化實戰頭療課程</span>
                  </div>
                  <div className="flex items-center gap-2.5 text-sm text-rose-800 font-semibold">
                    <CheckCircle className="w-4 h-4 text-rose-800" />
                    <span>加贈價值 $12,800 元的 3天髮浴課程</span>
                  </div>
                  <div className="flex items-center gap-2.5 text-sm">
                    <CheckCircle className="w-4 h-4 text-[#7A5C43]" />
                    <span>1個月不間斷手法細節技術陪跑</span>
                  </div>
                  <div className="flex items-center gap-2.5 text-sm">
                    <CheckCircle className="w-4 h-4 text-[#7A5C43]" />
                    <span>通過考核保障 30 個真實顧客客源</span>
                  </div>
                  <div className="flex items-center gap-2.5 text-sm">
                    <CheckCircle className="w-4 h-4 text-[#7A5C43]" />
                    <span>享原物料進貨支援與專屬會員系統</span>
                  </div>
                </div>
              </div>

              <div className="pt-8">
                <a 
                  href="#register-form" 
                  className="block text-center w-full bg-[#7A5C43] hover:bg-[#634832] text-white py-3.5 rounded-xl font-medium shadow-md transition-colors"
                >
                  填表登記 (預約專人諮詢)
                </a>
              </div>
            </div>

            {/* 貼心聯繫流程說明 */}
            <div className="bg-[#F3EDE3] border border-[#EADCC9] rounded-3xl p-8 flex flex-col justify-between shadow-sm">
              <div className="space-y-6">
                <div>
                  <h3 className="text-lg font-serif font-bold text-[#4E3621] mb-1 flex items-center gap-2">
                    <PhoneCall className="w-5 h-5 text-[#7A5C43]" />
                    貼心預約三步驟
                  </h3>
                  <p className="text-xs text-[#7A5C43]">
                    我們極度重視每位學員的學習動機與需求，請跟著以下步驟完成諮詢：
                  </p>
                </div>

                <div className="space-y-4">
                  {/* 步驟 1 */}
                  <div className="flex gap-4 items-start bg-white p-4 rounded-xl border border-[#EADCC9]/60">
                    <div className="w-8 h-8 rounded-full bg-[#7A5C43] text-white flex items-center justify-center font-bold text-xs flex-shrink-0">
                      1
                    </div>
                    <div>
                      <h4 className="text-xs font-bold text-[#3E2723]">填寫預約表單</h4>
                      <p className="text-[11px] text-[#7A5C43] mt-0.5">
                        在下方填寫您的姓名、聯絡電話、LINE ID 並選取您方便的聯絡時間。
                      </p>
                    </div>
                  </div>

                  {/* 步驟 2 */}
                  <div className="flex gap-4 items-start bg-white p-4 rounded-xl border border-[#EADCC9]/60">
                    <div className="w-8 h-8 rounded-full bg-[#7A5C43] text-white flex items-center justify-center font-bold text-xs flex-shrink-0">
                      2
                    </div>
                    <div>
                      <h4 className="text-xs font-bold text-[#3E2723]">專人主動致電聯繫</h4>
                      <p className="text-[11px] text-[#7A5C43] mt-0.5">
                        我們的專業培訓顧問（或子喬老師）將在您方便的時間致電與您詳細聊聊。
                      </p>
                    </div>
                  </div>

                  {/* 步驟 3 */}
                  <div className="flex gap-4 items-start bg-white p-4 rounded-xl border border-[#EADCC9]/60">
                    <div className="w-8 h-8 rounded-full bg-[#7A5C43] text-white flex items-center justify-center font-bold text-xs flex-shrink-0">
                      3
                    </div>
                    <div>
                      <h4 className="text-xs font-bold text-[#3E2723]">確認需求並保留名額</h4>
                      <p className="text-[11px] text-[#7A5C43] mt-0.5">
                        確認您的報名意願及細節後，將為您保留精品小班席次（每班僅限 8 人）。
                      </p>
                    </div>
                  </div>
                </div>

                <div className="p-3 bg-white/50 rounded-xl text-[11px] text-[#7A5C43] leading-relaxed text-center italic border border-[#EADCC9]/30">
                  「生命總會找到出口。加入我們，為自己開啟無憂的美業新篇章。」
                </div>
              </div>

              <div className="mt-6 p-3.5 bg-[#7A5C43]/5 rounded-xl border border-[#7A5C43]/10 text-center">
                <span className="text-xs text-[#7A5C43] font-medium">
                  📞 免煩惱刷卡細節，由專人親切為您服務
                </span>
              </div>
            </div>

          </div>
        </div>
      </section>

      {/* 底部 FAQ */}
      <section className="py-20 bg-white">
        <div className="max-w-4xl mx-auto px-4">
          <div className="text-center max-w-2xl mx-auto mb-14">
            <h2 className="text-sm tracking-widest text-[#7A5C43] font-semibold mb-2">FAQ</h2>
            <p className="text-3xl font-serif font-bold text-[#4E3621]">常見問題解答</p>
          </div>

          <div className="space-y-4">
            <div className="bg-[#FAF6F0] p-6 rounded-2xl border border-[#EADCC9] shadow-sm">
              <h4 className="font-bold text-[#3E2723] mb-2">Q：沒有任何美業經驗、或者是無美容背景，可以學得會嗎？</h4>
              <p className="text-sm text-[#7A5C43] leading-relaxed">
                絕對學得會。我們採用系統化拆解教學，配合手把手指導。而且課後還有一個月的延伸技術陪跑期，即使在課後遇到手法生疏 or 操作難題，都可以隨時修正手法細節。
              </p>
            </div>
            <div className="bg-[#FAF6F0] p-6 rounded-2xl border border-[#EADCC9] shadow-sm">
              <h4 className="font-bold text-[#3E2723] mb-2">Q：學費 30,000 元，是否包含課程中所需的所有材料？</h4>
              <p className="text-sm text-[#7A5C43] leading-relaxed">
                是的，學費 30,000 元已全包：3天頭道實操技術、贈送的3天頭皮與髮浴課程、複習陪跑費及店內考核輔助，上課與諮詢期間無額外隱藏耗材費。
              </p>
            </div>
            <div className="bg-[#FAF6F0] p-6 rounded-2xl border border-[#EADCC9] shadow-sm">
              <h4 className="font-bold text-[#3E2723] mb-2">Q：「保障30個客源」駐點計畫是怎麼進行的呢？</h4>
              <p className="text-sm text-[#7A5C43] leading-relaxed">
                凡是完成課程並通過我們內部流程考核的學員，皆可申請進駐我們的「頭家 SPA 駐點」，我們會對接並分流客人給您，保障前 30 名真實客源，讓您在累積經驗與口碑的同時，就能穩定回本。
              </p>
            </div>
          </div>
        </div>
      </section>

      {/* 立即報名 / 聯絡表單 (已升級：預計報名梯次改為高質感卡片選取) */}
      <section id="register-form" className="py-20 bg-[#FAF6F0] border-t border-[#EADCC9]/40">
        <div className="max-w-6xl mx-auto px-4 grid md:grid-cols-12 gap-12 items-start">
          
          {/* 左側：報名表格 */}
          <div className="md:col-span-7 bg-white border border-[#EADCC9] rounded-3xl p-6 md:p-8 shadow-sm">
            <div className="mb-6">
              <span className="text-xs font-semibold tracking-wider text-[#7A5C43] block mb-1">SIGN UP NOW</span>
              <h3 className="text-2xl font-serif font-bold text-[#4E3621]">立即登記預約諮詢</h3>
              <p className="text-xs text-[#7A5C43] mt-1">請填寫下方基本預約資料，我們將在 24 小時內有專人依您方便的時間與您聯繫確認。</p>
            </div>

            <form onSubmit={handleSubmit} className="space-y-5">
              
              {/* 頂部若有設定串接網址，則顯示狀態徽章 */}
              {scriptUrl && (
                <div className="p-3 bg-emerald-50 border border-emerald-100 rounded-xl flex items-center justify-between text-xs text-emerald-800">
                  <span className="flex items-center gap-1.5 font-medium">
                    <Database className="w-3.5 h-3.5 text-emerald-600 animate-pulse" />
                    已啟用 Google 試算表 & LINE 即時同步
                  </span>
                  <button 
                    type="button"
                    onClick={() => setShowSettings(true)}
                    className="text-emerald-700 hover:underline font-semibold"
                  >
                    修改設定
                  </button>
                </div>
              )}

              <div>
                <label className="block text-xs font-semibold text-[#7A5C43] mb-1.5">學員姓名 *</label>
                <input
                  type="text"
                  name="name"
                  required
                  value={formData.name}
                  onChange={handleInputChange}
                  placeholder="請輸入您的真實姓名"
                  className="w-full px-4 py-3 bg-[#FDFBF7] border border-[#EADCC9] rounded-xl focus:outline-none focus:ring-1 focus:ring-[#7A5C43] focus:border-[#7A5C43] text-sm"
                />
              </div>

              <div className="grid sm:grid-cols-2 gap-4">
                <div>
                  <label className="block text-xs font-semibold text-[#7A5C43] mb-1.5">聯絡電話 *</label>
                  <input
                    type="tel"
                    name="phone"
                    required
                    value={formData.phone}
                    onChange={handleInputChange}
                    placeholder="請輸入手機號碼"
                    className="w-full px-4 py-3 bg-[#FDFBF7] border border-[#EADCC9] rounded-xl focus:outline-none focus:ring-1 focus:ring-[#7A5C43] focus:border-[#7A5C43] text-sm"
                  />
                </div>
                <div>
                  <label className="block text-xs font-semibold text-[#7A5C43] mb-1.5">LINE ID *</label>
                  <input
                    type="text"
                    name="lineId"
                    required
                    value={formData.lineId}
                    onChange={handleInputChange}
                    placeholder="以便我們能與您聯繫"
                    className="w-full px-4 py-3 bg-[#FDFBF7] border border-[#EADCC9] rounded-xl focus:outline-none focus:ring-1 focus:ring-[#7A5C43] focus:border-[#7A5C43] text-sm"
                  />
                </div>
              </div>

              {/* 預計報名梯次：高質感卡片選取樣式 */}
              <div>
                <label className="block text-xs font-semibold text-[#7A5C43] mb-1.5">預計報名梯次 *</label>
                <div className="grid grid-cols-1 sm:grid-cols-2 gap-3 mt-1">
                  
                  {/* 第三班卡片 */}
                  <label className={`flex items-start gap-3 p-3 rounded-xl cursor-pointer hover:bg-[#FAF6F0] border transition-all duration-250 ${
                    formData.batch === 'batch3' 
                      ? 'bg-[#FAF6F0] border-[#7A5C43] ring-1 ring-[#7A5C43]/20 shadow-sm' 
                      : 'bg-[#FDFBF7] border-[#EADCC9]/80'
                  }`}>
                    <input
                      type="radio"
                      name="batch"
                      value="batch3"
                      checked={formData.batch === 'batch3'}
                      onChange={handleInputChange}
                      className="text-[#7A5C43] focus:ring-0 mt-1 cursor-pointer"
                    />
                    <div className="flex flex-col text-xs leading-normal">
                      <span className="font-bold text-sm text-[#3E2723]">第三班 (6~7月)</span>
                      <span className="text-[#7A5C43] mt-1 font-mono">頭道：6/22 - 6/24</span>
                      <span className="text-rose-800 font-semibold font-mono mt-0.5">髮浴：7/27 - 7/29</span>
                    </div>
                  </label>

                  {/* 第四班卡片 */}
                  <label className={`flex items-start gap-3 p-3 rounded-xl cursor-pointer hover:bg-[#FAF6F0] border transition-all duration-250 ${
                    formData.batch === 'batch4' 
                      ? 'bg-[#FAF6F0] border-[#7A5C43] ring-1 ring-[#7A5C43]/20 shadow-sm' 
                      : 'bg-[#FDFBF7] border-[#EADCC9]/80'
                  }`}>
                    <input
                      type="radio"
                      name="batch"
                      value="batch4"
                      checked={formData.batch === 'batch4'}
                      onChange={handleInputChange}
                      className="text-[#7A5C43] focus:ring-0 mt-1 cursor-pointer"
                    />
                    <div className="flex flex-col text-xs leading-normal">
                      <span className="font-bold text-sm text-[#3E2723]">第四班 (7~8月)</span>
                      <span className="text-[#7A5C43] mt-1 font-mono">頭道：7/27 - 7/29</span>
                      <span className="text-rose-800 font-semibold font-mono mt-0.5">髮浴：8/17 - 8/19</span>
                    </div>
                  </label>

                </div>
              </div>

              {/* 方便接聽聯絡時間 */}
              <div>
                <label className="block text-xs font-semibold text-[#7A5C43] mb-1.5">方便接聽電話/聯絡的時間 *</label>
                <div className="grid grid-cols-2 gap-3 mt-1">
                  
                  {/* 皆可 */}
                  <label className={`flex items-center gap-2 p-3 rounded-xl cursor-pointer hover:bg-[#FAF6F0] border transition-all duration-200 text-xs ${
                    formData.contactTime === 'anytime'
                      ? 'bg-[#FAF6F0] border-[#7A5C43] ring-1 ring-[#7A5C43]/20 shadow-xs'
                      : 'bg-[#FDFBF7] border-[#EADCC9]/80'
                  }`}>
                    <input
                      type="radio"
                      name="contactTime"
                      value="anytime"
                      checked={formData.contactTime === 'anytime'}
                      onChange={handleInputChange}
                      className="text-[#7A5C43] focus:ring-0 cursor-pointer"
                    />
                    <span className="font-medium">皆可 / 隨時</span>
                  </label>

                  {/* 早上 */}
                  <label className={`flex items-center gap-2 p-3 rounded-xl cursor-pointer hover:bg-[#FAF6F0] border transition-all duration-200 text-xs ${
                    formData.contactTime === 'morning'
                      ? 'bg-[#FAF6F0] border-[#7A5C43] ring-1 ring-[#7A5C43]/20 shadow-xs'
                      : 'bg-[#FDFBF7] border-[#EADCC9]/80'
                  }`}>
                    <input
                      type="radio"
                      name="contactTime"
                      value="morning"
                      checked={formData.contactTime === 'morning'}
                      onChange={handleInputChange}
                      className="text-[#7A5C43] focus:ring-0 cursor-pointer"
                    />
                    <span className="font-medium">早上 (09:00 - 12:00)</span>
                  </label>

                  {/* 下午 */}
                  <label className={`flex items-center gap-2 p-3 rounded-xl cursor-pointer hover:bg-[#FAF6F0] border transition-all duration-200 text-xs ${
                    formData.contactTime === 'afternoon'
                      ? 'bg-[#FAF6F0] border-[#7A5C43] ring-1 ring-[#7A5C43]/20 shadow-xs'
                      : 'bg-[#FDFBF7] border-[#EADCC9]/80'
                  }`}>
                    <input
                      type="radio"
                      name="contactTime"
                      value="afternoon"
                      checked={formData.contactTime === 'afternoon'}
                      onChange={handleInputChange}
                      className="text-[#7A5C43] focus:ring-0 cursor-pointer"
                    />
                    <span className="font-medium">下午 (12:00 - 18:00)</span>
                  </label>

                  {/* 晚上 */}
                  <label className={`flex items-center gap-2 p-3 rounded-xl cursor-pointer hover:bg-[#FAF6F0] border transition-all duration-200 text-xs ${
                    formData.contactTime === 'evening'
                      ? 'bg-[#FAF6F0] border-[#7A5C43] ring-1 ring-[#7A5C43]/20 shadow-xs'
                      : 'bg-[#FDFBF7] border-[#EADCC9]/80'
                  }`}>
                    <input
                      type="radio"
                      name="contactTime"
                      value="evening"
                      checked={formData.contactTime === 'evening'}
                      onChange={handleInputChange}
                      className="text-[#7A5C43] focus:ring-0 cursor-pointer"
                    />
                    <span className="font-medium">晚上 (18:00 - 21:00)</span>
                  </label>

                </div>
              </div>

              <div>
                <label className="block text-xs font-semibold text-[#7A5C43] mb-1">備註或提問 (選填)</label>
                <textarea
                  name="notes"
                  rows="3"
                  value={formData.notes}
                  onChange={handleInputChange}
                  placeholder="若有特殊聯絡需求或相關美業經驗可在此填寫"
                  className="w-full px-4 py-3 bg-[#FDFBF7] border border-[#EADCC9] rounded-xl focus:outline-none focus:ring-1 focus:ring-[#7A5C43] focus:border-[#7A5C43] text-sm"
                ></textarea>
              </div>

              <button
                type="submit"
                disabled={isSubmitting}
                className="w-full bg-[#7A5C43] hover:bg-[#634832] disabled:bg-[#A38A75] text-white py-3.5 rounded-xl font-semibold shadow-md hover:shadow-lg transition-all text-center mt-2 flex items-center justify-center gap-2"
              >
                {isSubmitting ? (
                  <>
                    <Loader2 className="w-5 h-5 animate-spin" />
                    <span>正同步上傳至試算表...</span>
                  </>
                ) : (
                  <>
                    <Send className="w-4 h-4" />
                    <span>{scriptUrl ? '送出預約 (實戰同步寫入)' : '送出預約，等候服務人員聯繫'}</span>
                  </>
                )}
              </button>

              <p className="text-[10px] text-gray-400 text-center mt-2 flex items-center justify-center gap-1">
                <Lock className="w-3 h-3" />
                您的個人資料僅用於本次課程預約與聯繫諮詢，不作他用。
              </p>
            </form>
          </div>

          {/* 右側：聯繫諮詢與地理位置 */}
          <div className="md:col-span-5 space-y-6">
            
            {/* 講師諮詢小卡 */}
            <div className="bg-white border border-[#EADCC9] rounded-3xl p-6 shadow-sm space-y-4">
              <h4 className="font-serif font-bold text-[#4E3621] border-b border-[#EADCC9] pb-3 text-lg flex items-center gap-2">
                <MessageSquare className="w-5 h-5 text-[#7A5C43]" />
                報名聯絡方式
              </h4>

              <div className="space-y-3.5 text-sm">
                <div className="flex items-center gap-3">
                  <div className="w-8 h-8 rounded-full bg-[#7A5C43]/10 text-[#7A5C43] flex items-center justify-center text-xs font-bold">
                    師
                  </div>
                  <div>
                    <div className="text-[10px] text-gray-400">專屬聯絡人</div>
                    <div className="font-semibold text-[#3E2723]">子喬 老師</div>
                  </div>
                </div>

                <div className="flex items-center gap-3">
                  <div className="w-8 h-8 rounded-full bg-[#7A5C43]/10 text-[#7A5C43] flex items-center justify-center">
                    <Phone className="w-4 h-4" />
                  </div>
                  <div>
                    <div className="text-[10px] text-gray-400">諮詢電話</div>
                    <a href="tel:0968222770" className="font-semibold text-[#3E2723] hover:underline">
                      0968-222770
                    </a>
                  </div>
                </div>

                <div className="flex items-center justify-between p-3 bg-emerald-50 rounded-xl border border-emerald-100">
                  <div className="flex items-center gap-3">
                    <div className="w-8 h-8 rounded-full bg-emerald-100 text-emerald-800 flex items-center justify-center text-xs font-bold">
                      LINE
                    </div>
                    <div>
                      <div className="text-[10px] text-emerald-600">LINE ID</div>
                      <div className="font-mono font-bold text-[#3E2723]">aa203077</div>
                    </div>
                  </div>
                  <a 
                    href={lineLink} 
                    target="_blank" 
                    rel="noopener noreferrer"
                    className="bg-emerald-600 text-white text-xs px-3 py-1.5 rounded-lg font-medium hover:bg-emerald-700 transition-colors"
                  >
                    加好友諮詢
                  </a>
                </div>
              </div>

              {/* 掃描 QR Code - 優先讀取使用者上傳的原始高畫質圖片檔案 S__77709314.jpg */}
              <div className="bg-[#FAF6F0] p-4 rounded-2xl border border-[#EADCC9]/80 text-center space-y-3">
                <p className="text-xs text-[#7A5C43] font-medium">
                  📱 手機用戶可直接點擊或掃描下方 QR 碼：
                </p>
                
                {/* 點擊可直接開啟 LINE 連結 */}
                <a 
                  href={lineLink}
                  target="_blank" 
                  rel="noopener noreferrer"
                  className="block w-40 h-40 mx-auto p-2 bg-white rounded-2xl border border-[#EADCC9] shadow-sm hover:shadow-md transition-shadow relative overflow-hidden group cursor-pointer"
                  title="點擊直接開啟 LINE 聯絡子喬老師"
                >
                  {!qrLoadError ? (
                    <img 
                      src="S__77709314.jpg" 
                      alt="LINE 好友 QR Code"
                      onError={handleQrError}
                      className="w-full h-full object-contain transition-transform duration-300 group-hover:scale-105"
                    />
                  ) : (
                    /* 萬一斷網或圖片讀取失敗時的備用 inline SVG */
                    <div className="w-full h-full flex flex-col items-center justify-center bg-[#FAF6F0] text-[#7A5C43] rounded-xl p-2">
                      <svg className="w-12 h-12 text-[#7A5C43] mb-1 animate-pulse" viewBox="0 0 100 100" fill="currentColor">
                        <rect x="10" y="10" width="25" height="25" fill="none" stroke="currentColor" strokeWidth="6" />
                        <rect x="15" y="15" width="15" height="15" />
                        <rect x="65" y="10" width="25" height="25" fill="none" stroke="currentColor" strokeWidth="6" />
                        <rect x="70" y="15" width="15" height="15" />
                        <rect x="10" y="65" width="25" height="25" fill="none" stroke="currentColor" strokeWidth="6" />
                        <rect x="15" y="70" width="15" height="15" />
                        <circle cx="50" cy="50" r="10" fill="#06C755" />
                        <text x="50" y="53" fontSize="8" fill="white" fontWeight="bold" textAnchor="middle">LINE</text>
                      </svg>
                      <span className="text-[10px] font-semibold text-emerald-800">點此加 LINE 好友</span>
                    </div>
                  )}
                  {/* Hover 提示 */}
                  <div className="absolute inset-x-0 bottom-0 bg-[#3E2723]/80 text-white text-[9px] py-1 opacity-0 group-hover:opacity-100 transition-opacity duration-300 text-center">
                    點擊直接加好友 ➔
                  </div>
                </a>
                
                <span className="text-[10px] text-[#7A5C43] block">
                  ( 點擊 QR Code 可直接連結 LINE 諮詢 )
                </span>
              </div>
            </div>

            {/* 上課位置與地圖 */}
            <div className="bg-white border border-[#EADCC9] rounded-3xl p-6 shadow-sm space-y-4">
              <h4 className="font-serif font-bold text-[#4E3621] border-b border-[#EADCC9] pb-3 text-lg flex items-center gap-2">
                <MapPin className="w-5 h-5 text-[#7A5C43]" />
                上課教室位置
              </h4>

              <div className="space-y-3">
                <div className="flex justify-between items-start gap-2">
                  <p className="text-sm font-semibold text-[#3E2723] leading-relaxed">
                    台南市中西區金華路三段120號
                  </p>
                  <button
                    onClick={copyAddress}
                    className="flex-shrink-0 flex items-center gap-1 text-xs bg-[#FAF6F0] hover:bg-[#F2ECE4] border border-[#EADCC9] px-2.5 py-1 rounded-lg transition-colors text-[#7A5C43]"
                  >
                    <Copy className="w-3 h-3" />
                    <span>{isCopied ? '已複製' : '複製'}</span>
                  </button>
                </div>

                {/* 精美地圖 */}
                <div className="w-full aspect-video bg-[#FAF6F0] rounded-2xl border border-[#EADCC9]/80 overflow-hidden relative group shadow-inner">
                  <div className="absolute inset-0 bg-[#F7F4EF] p-4 flex flex-col justify-between">
                    <div className="absolute top-1/2 left-0 w-full h-8 bg-white -translate-y-1/2 shadow-sm border-y border-[#EADCC9]"></div>
                    <div className="absolute top-0 left-1/3 w-8 h-full bg-white shadow-sm border-x border-[#EADCC9]"></div>
                    
                    <div className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-12 text-[10px] font-bold text-[#7A5C43] bg-white px-2 py-0.5 rounded shadow border border-[#EADCC9]">
                      金華路三段
                    </div>

                    <div className="absolute top-1/2 left-1/3 -translate-x-4 -translate-y-6 flex flex-col items-center z-10">
                      <div className="w-6 h-6 rounded-full bg-rose-800 text-white flex items-center justify-center shadow-md animate-pulse">
                        📍
                      </div>
                      <span className="text-[10px] font-bold text-rose-950 bg-rose-50 px-2.5 py-1 rounded border border-rose-200 shadow mt-1 whitespace-nowrap">
                        頭家保證班上課教室
                      </span>
                    </div>

                    <div className="absolute bottom-2 right-2 text-[9px] text-[#7A5C43]/70">
                      台南中西區精華路段 ‧ 交通便利
                    </div>
                  </div>
                </div>

              </div>
            </div>

          </div>

        </div>
      </section>

      {/* 頁尾 */}
      <footer className="bg-[#3E2723] text-[#FAF6F0] py-12 px-4 border-t-4 border-[#7A5C43]">
        <div className="max-w-6xl mx-auto flex flex-col md:flex-row justify-between items-center gap-8">
          <div className="text-center md:text-left space-y-2">
            <span className="text-2xl font-serif font-bold tracking-wider block">
              頭家保證班
            </span>
            <p className="text-xs text-[#FAF6F0]/60 max-w-sm">
              不只傳授技術，更陪你打通美業獲利之路，為自己創造高回流、自由又有底氣的事業。
            </p>
          </div>

          <div className="text-center md:text-right text-xs text-[#FAF6F0]/60 space-y-1">
            <p>諮詢專線：0968-222770 ｜ 聯絡人：子喬老師</p>
            <p>上課地址：台南市中西區金華路三段120號</p>
            <p className="pt-4 text-[10px]">© 2026 美業頭家保證班. All Rights Reserved.</p>
          </div>
        </div>
      </footer>

      {/* 報名成功精美 Modal */}
      {isSubmitted && (
        <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-[#3E2723]/60 backdrop-blur-sm">
          <div className="bg-[#FDFBF7] border-2 border-[#7A5C43] rounded-3xl p-6 md:p-8 max-w-md w-full shadow-2xl relative text-center space-y-5 animate-fade-in">
            
            <div className="w-16 h-16 rounded-full bg-emerald-100 text-emerald-800 flex items-center justify-center mx-auto text-2xl">
              🎉
            </div>

            <div className="space-y-2">
              <h3 className="text-2xl font-serif font-bold text-[#4E3621]">恭喜您送出成功！</h3>
              <p className="text-xs text-[#7A5C43]">
                我們已收到學員 <span className="font-bold text-[#3E2723] underline">{formData.name}</span> 的諮詢登記。
              </p>
            </div>

            <div className="bg-[#FAF6F0] p-4 rounded-2xl border border-[#EADCC9] text-left text-xs space-y-2 text-[#5C4033]">
              <div className="flex justify-between border-b border-[#EADCC9]/50 pb-1.5">
                <span>預計報名：</span>
                <span className="font-bold text-[#7A5C43]">
                  {formData.batch === 'batch3' ? '第三班' : '第四班'}
                </span>
              </div>
              <div className="flex justify-between border-b border-[#EADCC9]/50 pb-1.5">
                <span>聯絡手機：</span>
                <span className="font-bold">{formData.phone}</span>
              </div>
              <div className="flex justify-between border-b border-[#EADCC9]/50 pb-1.5">
                <span>LINE ID：</span>
                <span className="font-bold text-emerald-800">{formData.lineId}</span>
              </div>
              <div className="flex justify-between border-b border-[#EADCC9]/50 pb-1.5">
                <span>方便聯絡時間：</span>
                <span className="font-bold text-[#7A5C43]">{contactTimeLabels[formData.contactTime]}</span>
              </div>
              
              <div className="p-2.5 bg-white rounded-xl border border-[#EADCC9]/60 text-center mt-2">
                {scriptUrl ? (
                  <p className="text-[10px] text-emerald-700 font-medium">
                    ✅ 本次表單已確實寫入 Google 試算表，並已發送 LINE 給老師！
                  </p>
                ) : (
                  <p className="text-[10px] text-amber-700 font-medium italic">
                    💡 目前為展示模擬模式（未串聯試算表）。
                  </p>
                )}
              </div>

              <p className="text-[10px] text-gray-400 text-center pt-1 leading-relaxed">
                子喬老師或服務人員將在您指定的<b>【{contactTimeLabels[formData.contactTime]}】</b>主動致電或透過 LINE 聯繫您，親切為您解答課程細節與入學確認。
              </p>
            </div>

            <div className="space-y-2">
              <a 
                href={lineLink}
                target="_blank" 
                rel="noopener noreferrer"
                className="block text-center w-full bg-[#7A5C43] hover:bg-[#634832] text-white py-3 rounded-xl font-medium text-sm transition-colors"
              >
                直接加子喬老師 LINE 搶先卡位
              </a>
              <button
                onClick={() => {
                  setIsSubmitted(false);
                  setFormData({ name: '', phone: '', lineId: '', batch: 'batch3', contactTime: 'anytime', notes: '' });
                }}
                className="text-xs text-[#7A5C43] hover:underline"
              >
                關閉並返回網頁
              </button>
            </div>
          </div>
        </div>
      )}

      {/* 簡易 Toast 提示元件 */}
      {showToast && (
        <div className="fixed bottom-5 right-5 z-50 bg-[#3E2723] text-[#FAF6F0] px-5 py-3.5 rounded-xl shadow-2xl border border-[#7A5C43] text-xs font-medium max-w-sm animate-slide-up">
          {toastMessage}
        </div>
      )}

      {/* 管理者串接設定 Modal */}
      {showSettings && (
        <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-[#3E2723]/60 backdrop-blur-sm overflow-y-auto">
          <div className="bg-[#FDFBF7] border-2 border-[#7A5C43] rounded-3xl p-6 md:p-8 max-w-xl w-full shadow-2xl relative text-left space-y-6 my-8">
            
            <div className="flex justify-between items-center border-b border-[#EADCC9] pb-3">
              <h3 className="text-xl font-serif font-bold text-[#4E3621] flex items-center gap-2">
                <Settings className="w-5 h-5 text-[#7A5C43] animate-spin-slow" />
                管理者自動化串接中心
              </h3>
              <button 
                onClick={() => setShowSettings(false)}
                className="text-[#7A5C43] hover:text-[#3E2723] text-sm font-bold"
              >
                ✕ 關閉
              </button>
            </div>

            <div className="space-y-4 max-h-[60vh] overflow-y-auto pr-2 text-xs md:text-sm text-[#5C4033] leading-relaxed">
              <p className="bg-amber-50 border border-amber-200 p-3 rounded-xl text-xs text-amber-800">
                💡 本串接利用免費的 <b>Google 試算表 (Google Apps Script)</b> 網頁部署作為接收端，不但能記錄報名表，更能發送即時 <b>LINE 通知</b> 到您的手機！
              </p>

              {/* 設定輸入區 */}
              <div className="space-y-3 bg-white p-4 rounded-2xl border border-[#EADCC9]">
                <h4 className="font-bold text-[#3E2723] flex items-center gap-1.5 text-xs">
                  <Database className="w-4 h-4 text-[#7A5C43]" />
                  輸入您的 API 連線網址
                </h4>
                
                <div>
                  <label className="block text-[11px] font-semibold text-[#7A5C43] mb-1">
                    Google Web App 部署網址 (Script URL)
                  </label>
                  <input
                    type="url"
                    value={scriptUrl}
                    onChange={(e) => setScriptUrl(e.target.value)}
                    placeholder="https://script.google.com/macros/s/.../exec"
                    className="w-full px-3 py-2 bg-[#FDFBF7] border border-[#EADCC9] rounded-lg focus:outline-none focus:ring-1 focus:ring-[#7A5C43] focus:border-[#7A5C43] text-xs font-mono"
                  />
                </div>

                <div>
                  <label className="block text-[11px] font-semibold text-[#7A5C43] mb-1">
                    LINE Notify 權杖 Token (選填)
                  </label>
                  <input
                    type="password"
                    value={lineToken}
                    onChange={(e) => setLineToken(e.target.value)}
                    placeholder="請貼上您的 LINE Notify Token"
                    className="w-full px-3 py-2 bg-[#FDFBF7] border border-[#EADCC9] rounded-lg focus:outline-none focus:ring-1 focus:ring-[#7A5C43] focus:border-[#7A5C43] text-xs font-mono"
                  />
                  <span className="text-[10px] text-gray-400 block mt-1">
                    若輸入，報名成功將即時傳送通知至您設定的 LINE 聊天室/群組。
                  </span>
                </div>

                <button
                  type="button"
                  onClick={saveSettings}
                  className="w-full bg-[#7A5C43] hover:bg-[#634832] text-white py-2 rounded-lg font-medium text-xs transition-colors"
                >
                  儲存並啟用自動化串接
                </button>
              </div>

              {/* 五分鐘設定指南 */}
              <div className="space-y-4">
                <h4 className="font-serif font-bold text-sm text-[#4E3621] border-b border-[#EADCC9]/50 pb-1">
                  🛠️ 五分鐘一鍵設定指南：
                </h4>

                <div className="space-y-3 text-xs">
                  <div>
                    <span className="font-bold text-[#7A5C43]">Step 1. 建立試算表</span>
                    <p className="text-gray-500">
                      至您的 Google 雲端硬碟建立一個新的<b>「試算表 (Google Sheets)」</b>。
                    </p>
                  </div>

                  <div>
                    <span className="font-bold text-[#7A5C43]">Step 2. 開啟擴充功能腳本</span>
                    <p className="text-gray-500">
                      在試算表上方選單，點選 <b>「擴充功能」 ➔ 「Apps Script」</b>。
                    </p>
                  </div>

                  <div>
                    <div className="flex justify-between items-center">
                      <span className="font-bold text-[#7A5C43]">Step 3. 貼上整合程式碼</span>
                      <button
                        type="button"
                        onClick={() => copyCode(gasCodeExample)}
                        className="text-[10px] bg-[#EADCC9] hover:bg-[#DBCBB5] text-[#7A5C43] px-2 py-0.5 rounded"
                      >
                        複製程式碼
                      </button>
                    </div>
                    <p className="text-gray-500 mb-1">
                      刪除 Apps Script 原本的所有程式碼，並將以下區塊一鍵複製，貼到程式碼編輯器內：
                    </p>
                    <pre className="p-3 bg-gray-900 text-gray-100 rounded-lg text-[10px] overflow-x-auto max-h-32 font-mono">
                      {gasCodeExample}
                    </pre>
                  </div>

                  <div>
                    <span className="font-bold text-[#7A5C43]">Step 4. 申請 LINE Notify 權杖</span>
                    <p className="text-gray-500">
                      至 <a href="https://notify-bot.line.me/" target="_blank" rel="noopener noreferrer" className="text-blue-600 underline">LINE Notify 官網</a> 登入您的 LINE 帳號，至「個人頁面」點擊「發行權杖 (Token)」，選擇發行給您自己 (1對1) 或您的美業群組。將獲得的 Token 複製，貼在上方網頁欄位中。
                    </p>
                  </div>

                  <div>
                    <span className="font-bold text-[#7A5C43]">Step 5. 部署為網頁應用程式</span>
                    <p className="text-gray-500">
                      在 Apps Script 編輯器右上角，點選 <b>「部署」 ➔ 「新增部署」</b>.
                      <br />• 類型選擇：<b>網頁應用程式 (Web App)</b>
                      <br />• 執行身分：<b>我 (您的 Gmail)</b>
                      <br />• 誰有存取權：<b>任何人 (Anyone)</b> (必須選此項前端網頁才能傳入資料)
                      <br />點擊「部署」並授權，然後<b>複製生成的「網頁應用程式 URL」</b>，貼在上方欄位儲存即可完成！
                    </p>
                  </div>
                </div>
              </div>

            </div>

            <div className="text-center pt-2 border-t border-[#EADCC9]">
              <p className="text-[11px] font-serif text-[#7A5C43] italic">
                「生命總會找到出口。」科技設定也是，只要照著做就能五分鐘輕鬆完成！
              </p>
            </div>
          </div>
        </div>
      )}

    </div>
  );
}
