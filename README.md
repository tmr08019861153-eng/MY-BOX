import React, { useState, useEffect } from 'react';
import { Clipboard, Send, Inbox, List, CheckCircle, MessageSquare, Heart, AlertCircle, Trash2, ChevronRight, Settings, Printer, QrCode, X, Smile, Cloud, CloudRain, Sun, Stars } from 'lucide-react';

const App = () => {
  const [view, setView] = useState('user'); // 'user', 'admin', 'poster'
  const [userMode, setUserMode] = useState('simple'); // 'simple' (一言) or 'positive' (ポジティブ)
  const [submissions, setSubmissions] = useState([]);
  const [statusMessage, setStatusMessage] = useState('');

  // フォーム状態
  const [simpleForm, setSimpleForm] = useState({
    content: '',
    mood: '☀️',
    isAnonymous: true
  });

  const [positiveForm, setPositiveForm] = useState({
    hope: '',
    thanks: '',
    isAnonymous: true
  });

  // 投稿処理
  const handlePost = (type, data) => {
    const newSubmission = {
      id: Date.now(),
      type: type, // '一言メッセージ' or 'ポジティブ形式'
      data: data,
      timestamp: new Date().toLocaleString('ja-JP'),
      status: '未対応'
    };

    setSubmissions([newSubmission, ...submissions]);
    
    // フォームリセット
    setSimpleForm({ content: '', mood: '☀️', isAnonymous: true });
    setPositiveForm({ hope: '', thanks: '', isAnonymous: true });

    setStatusMessage('送信が完了しました！');
    setTimeout(() => setStatusMessage(''), 3000);
  };

  const updateStatus = (id, newStatus) => {
    setSubmissions(submissions.map(s => s.id === id ? { ...s, status: newStatus } : s));
  };

  const deleteSubmission = (id) => {
    setSubmissions(submissions.filter(s => s.id !== id));
  };

  return (
    <div className="min-h-screen bg-slate-100 font-sans text-slate-800 pb-10">
      {/* ヘッダー */}
      <header className="bg-white border-b border-slate-200 sticky top-0 z-50">
        <div className="max-w-md mx-auto px-4 h-16 flex items-center justify-between">
          <div className="flex items-center gap-2">
            <div className="bg-blue-600 p-1.5 rounded-lg shadow-sm">
              <Inbox className="text-white w-5 h-5" />
            </div>
            <h1 className="font-black text-lg tracking-tighter">なんでもBOX Mobile</h1>
          </div>
          <button 
            onClick={() => setView(view === 'user' ? 'admin' : 'user')}
            className="text-xs font-bold text-slate-400 hover:text-blue-600 border border-slate-200 px-3 py-1.5 rounded-full transition-all"
          >
            {view === 'user' ? '管理者用' : '投稿画面へ'}
          </button>
        </div>
      </header>

      <main className="max-w-md mx-auto px-4 py-6">
        {view === 'user' ? (
          <div className="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
            {/* モード切替タブ */}
            <div className="flex bg-slate-200 p-1 rounded-2xl shadow-inner">
              <button 
                onClick={() => setUserMode('simple')}
                className={`flex-1 py-3 rounded-xl font-bold text-sm transition-all ${userMode === 'simple' ? 'bg-white shadow-sm text-orange-600' : 'text-slate-500'}`}
              >
                一言メッセージ
              </button>
              <button 
                onClick={() => setUserMode('positive')}
                className={`flex-1 py-3 rounded-xl font-bold text-sm transition-all ${userMode === 'positive' ? 'bg-white shadow-sm text-blue-600' : 'text-slate-500'}`}
              >
                ポジティブ形式
              </button>
            </div>

            {statusMessage && (
              <div className="bg-green-500 text-white px-4 py-3 rounded-2xl flex items-center justify-center gap-2 font-bold shadow-lg shadow-green-100 animate-bounce">
                <CheckCircle className="w-5 h-5" />
                {statusMessage}
              </div>
            )}

            {userMode === 'simple' ? (
              /* 案1：一言・ふせんサイズ形式 */
              <div className="bg-white rounded-[32px] shadow-xl border border-orange-100 overflow-hidden transform transition-all active:scale-[0.99]">
                <div className="bg-orange-400 p-4 text-white">
                  <h2 className="font-black text-lg flex items-center gap-2">
                    <MessageSquare className="w-5 h-5" /> なんでもBOX 一言メッセージ
                  </h2>
                </div>
                <div className="p-6 space-y-6">
                  <div className="bg-orange-50 rounded-2xl p-4 border border-orange-100">
                    <label className="block text-xs font-black text-orange-600 mb-2 uppercase tracking-widest">【 伝えたいこと 】</label>
                    <textarea 
                      className="w-full bg-transparent border-none outline-none text-slate-700 font-bold placeholder-orange-200 resize-none min-h-[120px]"
                      placeholder="サクッと一言どうぞ..."
                      value={simpleForm.content}
                      onChange={(e) => setSimpleForm({...simpleForm, content: e.target.value})}
                    />
                  </div>

                  <div>
                    <label className="block text-xs font-black text-slate-400 mb-4 uppercase tracking-widest">【 あなたの今の気持ち 】</label>
                    <div className="flex justify-between gap-2">
                      {[
                        { icon: '☀️', label: '前向き', color: 'bg-yellow-100 border-yellow-400 text-yellow-700' },
                        { icon: '☁️', label: '改善希望', color: 'bg-slate-100 border-slate-400 text-slate-700' },
                        { icon: '☔️', label: '助けて！', color: 'bg-blue-100 border-blue-400 text-blue-700' }
                      ].map((m) => (
                        <button
                          key={m.icon}
                          onClick={() => setSimpleForm({...simpleForm, mood: m.icon})}
                          className={`flex-1 flex flex-col items-center p-3 rounded-2xl border-2 transition-all ${simpleForm.mood === m.icon ? m.color : 'bg-white border-slate-100 text-slate-300'}`}
                        >
                          <span className="text-3xl mb-1">{m.icon}</span>
                          <span className="text-[10px] font-black">{m.label}</span>
                        </button>
                      ))}
                    </div>
                  </div>

                  <button 
                    onClick={() => handlePost('一言メッセージ', simpleForm)}
                    disabled={!simpleForm.content}
                    className="w-full bg-orange-500 hover:bg-orange-600 disabled:bg-slate-200 text-white font-black py-4 rounded-2xl shadow-lg shadow-orange-100 transition-all flex items-center justify-center gap-2"
                  >
                    <Send className="w-5 h-5" /> 投函する
                  </button>
                </div>
              </div>
            ) : (
              /* 案3：ポジティブ形式 */
              <div className="bg-white rounded-[32px] shadow-xl border border-blue-100 overflow-hidden transform transition-all active:scale-[0.99]">
                <div className="bg-blue-600 p-4 text-white">
                  <h2 className="font-black text-lg flex items-center gap-2">
                    <Stars className="w-5 h-5" /> 「なんでも」投稿カード
                  </h2>
                </div>
                <div className="p-6 space-y-5">
                  <div className="bg-blue-50 rounded-2xl p-4 border border-blue-100">
                    <label className="flex items-center gap-2 text-xs font-black text-blue-700 mb-2 uppercase tracking-widest">
                      <div className="w-3 h-3 bg-white border border-blue-300"></div>
                      こうなったら嬉しい！（改善・提案）
                    </label>
                    <textarea 
                      className="w-full bg-transparent border-none outline-none text-slate-700 font-bold placeholder-blue-200 resize-none min-h-[80px]"
                      placeholder="環境を良くするアイデア..."
                      value={positiveForm.hope}
                      onChange={(e) => setPositiveForm({...positiveForm, hope: e.target.value})}
                    />
                  </div>

                  <div className="bg-pink-50 rounded-2xl p-4 border border-pink-100">
                    <label className="flex items-center gap-2 text-xs font-black text-pink-700 mb-2 uppercase tracking-widest">
                      <div className="w-3 h-3 bg-white border border-pink-300"></div>
                      伝えたい「ありがとう」！（感謝）
                    </label>
                    <textarea 
                      className="w-full bg-transparent border-none outline-none text-slate-700 font-bold placeholder-pink-200 resize-none min-h-[80px]"
                      placeholder="〇〇さんへの感謝など..."
                      value={positiveForm.thanks}
                      onChange={(e) => setPositiveForm({...positiveForm, thanks: e.target.value})}
                    />
                  </div>

                  <p className="text-[10px] text-center text-slate-400 font-bold">
                    ※どちらか一方だけの記入でも大歓迎です！
                  </p>

                  <button 
                    onClick={() => handlePost('ポジティブ形式', positiveForm)}
                    disabled={!positiveForm.hope && !positiveForm.thanks}
                    className="w-full bg-blue-600 hover:bg-blue-700 disabled:bg-slate-200 text-white font-black py-4 rounded-2xl shadow-lg shadow-blue-100 transition-all flex items-center justify-center gap-2"
                  >
                    <Heart className="w-5 h-5" /> 感謝・提案を届ける
                  </button>
                </div>
              </div>
            )}
            
            <p className="text-center text-xs text-slate-400 font-bold">
              🔒 匿名で送信されます（特定されることはありません）
            </p>
          </div>
        ) : (
          /* 管理者画面：届いた内容の表示 */
          <div className="space-y-4 animate-in slide-in-from-right duration-500">
            <h2 className="text-xl font-black mb-4">届いたご意見一覧 ({submissions.length})</h2>
            {submissions.length === 0 ? (
              <div className="bg-white p-10 rounded-3xl border-2 border-dashed border-slate-200 text-center text-slate-400 font-bold">
                まだ投稿はありません
              </div>
            ) : (
              submissions.map((item) => (
                <div key={item.id} className="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
                  <div className={`h-1 ${item.type === '一言メッセージ' ? 'bg-orange-400' : 'bg-blue-500'}`}></div>
                  <div className="p-4">
                    <div className="flex justify-between items-start mb-2">
                      <span className="text-[10px] font-black uppercase text-slate-400 tracking-widest">{item.type}</span>
                      <span className="text-[10px] font-bold text-slate-300">{item.timestamp}</span>
                    </div>
                    
                    {item.type === '一言メッセージ' ? (
                      <div className="flex gap-4">
                        <div className="text-3xl bg-slate-50 w-16 h-16 flex items-center justify-center rounded-2xl shrink-0">{item.data.mood}</div>
                        <p className="text-slate-700 font-bold py-1 leading-relaxed">{item.data.content}</p>
                      </div>
                    ) : (
                      <div className="space-y-2">
                        {item.data.hope && (
                          <div className="flex gap-2">
                            <span className="bg-blue-100 text-blue-700 text-[10px] px-2 py-0.5 rounded h-fit shrink-0 mt-1 font-black">提案</span>
                            <p className="text-slate-700 font-bold text-sm">{item.data.hope}</p>
                          </div>
                        )}
                        {item.data.thanks && (
                          <div className="flex gap-2">
                            <span className="bg-pink-100 text-pink-700 text-[10px] px-2 py-0.5 rounded h-fit shrink-0 mt-1 font-black">感謝</span>
                            <p className="text-slate-700 font-bold text-sm">{item.data.thanks}</p>
                          </div>
                        )}
                      </div>
                    )}

                    <div className="mt-4 pt-4 border-t border-slate-50 flex justify-between items-center">
                      <div className="flex gap-1">
                        {['未対応', '完了'].map(st => (
                          <button 
                            key={st}
                            onClick={() => updateStatus(item.id, st)}
                            className={`text-[9px] font-black px-2 py-1 rounded ${item.status === st ? 'bg-slate-800 text-white' : 'bg-slate-100 text-slate-400'}`}
                          >
                            {st}
                          </button>
                        ))}
                      </div>
                      <button onClick={() => deleteSubmission(item.id)} className="text-slate-300 hover:text-red-500 transition-colors">
                        <Trash2 className="w-4 h-4" />
                      </button>
                    </div>
                  </div>
                </div>
              ))
            )}
          </div>
        )}
      </main>

      <footer className="max-w-md mx-auto px-4 text-center mt-4">
        <p className="text-[10px] text-slate-400 font-bold tracking-widest uppercase">© Workplace Feedback System</p>
      </footer>
    </div>
  );
};

export default App;
