import React, { useState, useEffect } from 'react';
import { initializeApp } from 'firebase/app';
import { 
  getFirestore, 
  collection, 
  doc, 
  setDoc, 
  onSnapshot, 
  updateDoc, 
  addDoc,
  deleteDoc
} from 'firebase/firestore';
import { 
  getAuth, 
  signInAnonymously, 
  signInWithCustomToken, 
  onAuthStateChanged 
} from 'firebase/auth';
import { 
  ChefHat, 
  Gift, 
  CheckCircle, 
  User, 
  Plus, 
  LayoutDashboard, 
  Heart,
  Share2,
  Download,
  Trash2,
  Info,
  ClipboardList,
  AlertCircle
} from 'lucide-react';

/* NOTA PARA DEPLOY NO GITHUB PAGES:
  Para que este site funcione fora deste ambiente, você precisará substituir 
  o objeto firebaseConfig abaixo pelas credenciais que você obterá no 
  console do Firebase (conforme o tutorial enviado).
*/
const firebaseConfig = typeof __firebase_config !== 'undefined' 
  ? JSON.parse(__firebase_config) 
  : { 
      apiKey: "SUA_API_KEY_AQUI", 
      authDomain: "SEU_APP.firebaseapp.com", 
      projectId: "SEU_PROJECT_ID", 
      storageBucket: "SEU_APP.appspot.com", 
      messagingSenderId: "ID", 
      appId: "APP_ID" 
    };

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'kitchen-shower-registry-v3';

const INITIAL_GIFTS = [
  { name: 'Liquidificador', category: 'Eletro' },
  { name: 'Batedeira', category: 'Eletro' },
  { name: 'Jogo de Panelas', category: 'Cozinha' },
  { name: 'Conjunto de Facas', category: 'Utensílios' },
  { name: 'Escorredor de Pratos', category: 'Utensílios' },
  { name: 'Jogo de Toalhas de Banho', category: 'Cama/Banho' },
  { name: 'Potes Herméticos', category: 'Organização' },
  { name: 'Fritadeira Elétrica (Air Fryer)', category: 'Eletro' },
  { name: 'Aparelho de Jantar', category: 'Cozinha' },
  { name: 'Jogo de Copos', category: 'Cozinha' },
];

export default function App() {
  const [user, setUser] = useState(null);
  const [gifts, setGifts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [guestName, setGuestName] = useState('');
  const [view, setView] = useState('guest');
  const [newItemName, setNewItemName] = useState('');
  const [copyStatus, setCopyStatus] = useState('Copiar Link');
  const [showConfirm, setShowConfirm] = useState(null);

  useEffect(() => {
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (error) {
        console.error("Erro na autenticação:", error);
      }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, setUser);
    return () => unsubscribe();
  }, []);

  useEffect(() => {
    if (!user) return;
    const giftsRef = collection(db, 'artifacts', appId, 'public', 'data', 'gifts');
    const unsubscribe = onSnapshot(giftsRef, (snapshot) => {
      const giftsData = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      if (giftsData.length === 0 && loading) {
        seedData();
      } else {
        setGifts(giftsData);
        setLoading(false);
      }
    }, (error) => {
      console.error("Erro no Firestore:", error);
      setLoading(false);
    });
    return () => unsubscribe();
  }, [user]);

  const seedData = async () => {
    const giftsRef = collection(db, 'artifacts', appId, 'public', 'data', 'gifts');
    for (const item of INITIAL_GIFTS) {
      await addDoc(giftsRef, { ...item, claimedBy: null, claimedAt: null });
    }
  };

  const claimGift = async (giftId) => {
    if (!guestName.trim()) return;
    const giftRef = doc(db, 'artifacts', appId, 'public', 'data', 'gifts', giftId);
    try {
      await updateDoc(giftRef, { claimedBy: guestName, claimedAt: new Date().toISOString() });
      setShowConfirm(null);
    } catch (error) {
      console.error("Erro ao reservar presente:", error);
    }
  };

  const addGiftItem = async () => {
    if (!newItemName.trim()) return;
    const giftsRef = collection(db, 'artifacts', appId, 'public', 'data', 'gifts');
    await addDoc(giftsRef, { name: newItemName, category: 'Outros', claimedBy: null, claimedAt: null });
    setNewItemName('');
  };

  const deleteGift = async (id) => {
    const giftRef = doc(db, 'artifacts', appId, 'public', 'data', 'gifts', id);
    await deleteDoc(giftRef);
  };

  const exportToCSV = () => {
    const headers = ["Item", "Categoria", "Convidado", "Data"];
    const rows = gifts.map(g => [
      g.name, 
      g.category, 
      g.claimedBy || "Disponível", 
      g.claimedAt ? new Date(g.claimedAt).toLocaleDateString('pt-BR') : ""
    ]);
    const csvContent = "\uFEFF" + [headers, ...rows].map(e => e.join(",")).join("\n");
    const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
    const link = document.createElement("a");
    link.href = URL.createObjectURL(blob);
    link.download = "lista_presentes_cha_cozinha.csv";
    link.click();
  };

  const copyToClipboard = () => {
    const url = window.location.href;
    const textArea = document.createElement("textarea");
    textArea.value = url;
    document.body.appendChild(textArea);
    textArea.select();
    try {
      document.execCommand('copy');
      setCopyStatus('Copiado!');
      setTimeout(() => setCopyStatus('Copiar Link'), 2000);
    } catch (err) {
      setCopyStatus('Erro');
    }
    document.body.removeChild(textArea);
  };

  if (loading) {
    return (
      <div className="flex items-center justify-center min-h-screen bg-pink-50">
        <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-pink-500"></div>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-stone-50 text-stone-800 font-sans p-4 md:p-8">
      <div className="max-w-4xl mx-auto">
        <header className="text-center mb-8 space-y-4">
          <div className="flex justify-center mb-2">
            <div className="bg-pink-100 p-4 rounded-full shadow-inner">
              <ChefHat size={40} className="text-pink-600" />
            </div>
          </div>
          <h1 className="text-4xl font-serif font-bold text-stone-900 italic">Nosso Chá de Cozinha</h1>
          
          <div className="flex flex-wrap justify-center gap-3 mt-6">
            <button 
              onClick={() => setView('guest')}
              className={`flex items-center gap-2 px-6 py-2 rounded-full transition-all text-sm font-medium ${view === 'guest' ? 'bg-pink-600 text-white shadow-lg' : 'bg-white border border-stone-200 shadow-sm'}`}
            >
              <Gift size={16} /> Lista de Presentes
            </button>
            <button 
              onClick={() => setView('admin')}
              className={`flex items-center gap-2 px-6 py-2 rounded-full transition-all text-sm font-medium ${view === 'admin' ? 'bg-stone-800 text-white shadow-lg' : 'bg-white border border-stone-200 shadow-sm'}`}
            >
              <LayoutDashboard size={16} /> Gestão & Dados
            </button>
            <button 
              onClick={copyToClipboard}
              className="flex items-center gap-2 px-6 py-2 rounded-full bg-white border border-stone-200 text-sm font-medium hover:bg-stone-50 transition-all shadow-sm"
            >
              <Share2 size={16} /> {copyStatus}
            </button>
          </div>
        </header>

        {view === 'guest' ? (
          <div className="space-y-6 animate-in fade-in duration-500">
            <div className="bg-white p-6 rounded-2xl shadow-sm border border-stone-100">
              <label className="block text-sm font-semibold text-stone-600 mb-3 flex items-center gap-2">
                <User size={18} className="text-pink-500" /> 
                Seu nome completo:
              </label>
              <input 
                type="text" 
                value={guestName}
                onChange={(e) => setGuestName(e.target.value)}
                placeholder="Ex: Maria Clara Souza"
                className="w-full px-4 py-3 rounded-xl border border-stone-200 focus:ring-2 focus:ring-pink-400 outline-none transition-all text-lg"
              />
            </div>

            <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
              {gifts.sort((a, b) => (a.claimedBy ? 1 : -1)).map((gift) => (
                <div 
                  key={gift.id} 
                  className={`relative p-5 rounded-2xl border transition-all flex justify-between items-center ${
                    gift.claimedBy 
                      ? 'bg-stone-100 border-transparent opacity-70' 
                      : 'bg-white border-stone-200 hover:border-pink-200 hover:shadow-lg'
                  }`}
                >
                  <div className="flex items-center gap-4">
                    <div className={`p-3 rounded-xl ${gift.claimedBy ? 'bg-stone-200' : 'bg-pink-50'}`}>
                      <Gift className={gift.claimedBy ? 'text-stone-400' : 'text-pink-500'} size={24} />
                    </div>
                    <div>
                      <h3 className={`font-bold ${gift.claimedBy ? 'text-stone-500 line-through' : 'text-stone-900'}`}>
                        {gift.name}
                      </h3>
                      <span className="text-[10px] uppercase tracking-widest text-stone-400 font-bold">{gift.category}</span>
                    </div>
                  </div>

                  {gift.claimedBy ? (
                    <div className="text-right">
                      <span className="block text-[10px] uppercase text-stone-400 font-bold">Reservado por</span>
                      <span className="text-sm font-bold text-stone-700">{gift.claimedBy}</span>
                    </div>
                  ) : (
                    <button 
                      onClick={() => setShowConfirm(gift.id)}
                      disabled={!guestName}
                      className={`px-5 py-2 rounded-xl text-sm font-bold transition-all ${
                        guestName ? 'bg-stone-900 text-white hover:bg-stone-800' : 'bg-stone-100 text-stone-300'
                      }`}
                    >
                      Escolher
                    </button>
                  )}

                  {showConfirm === gift.id && (
                    <div className="absolute inset-0 bg-white/95 rounded-2xl flex flex-col items-center justify-center p-4 z-10 animate-in fade-in zoom-in duration-200">
                      <p className="text-xs font-bold text-stone-500 mb-2">Confirmar escolha deste item?</p>
                      <div className="flex gap-2">
                        <button 
                          onClick={() => claimGift(gift.id)}
                          className="bg-green-600 text-white px-4 py-1.5 rounded-lg text-xs font-bold"
                        >Sim</button>
                        <button 
                          onClick={() => setShowConfirm(null)}
                          className="bg-stone-200 text-stone-600 px-4 py-1.5 rounded-lg text-xs font-bold"
                        >Não</button>
                      </div>
                    </div>
                  )}
                </div>
              ))}
            </div>
          </div>
        ) : (
          <div className="space-y-6 animate-in slide-in-from-bottom-4 duration-500">
            <div className="bg-white rounded-3xl shadow-xl border border-stone-100 overflow-hidden">
              <div className="p-8 bg-stone-900 text-white flex justify-between items-start">
                <div>
                  <h2 className="text-2xl font-serif italic flex items-center gap-3">
                    <ClipboardList className="text-pink-400" /> Painel da Noiva/Noivo
                  </h2>
                  <p className="text-stone-400 text-sm mt-2">Dados salvos em tempo real no banco de dados.</p>
                </div>
                <button 
                  onClick={exportToCSV}
                  className="bg-pink-600 hover:bg-pink-500 text-white px-4 py-2 rounded-xl text-xs font-bold flex items-center gap-2 transition-all shadow-lg"
                >
                  <Download size={14} /> Exportar Planilha
                </button>
              </div>

              <div className="grid grid-cols-2 sm:grid-cols-3 gap-4 p-6 bg-stone-50 border-b border-stone-100">
                <div className="bg-white p-4 rounded-2xl border border-stone-200 shadow-sm">
                  <span className="block text-[10px] uppercase text-stone-400 font-bold mb-1">Total de Itens</span>
                  <span className="text-2xl font-bold">{gifts.length}</span>
                </div>
                <div className="bg-white p-4 rounded-2xl border border-stone-200 shadow-sm">
                  <span className="block text-[10px] uppercase text-stone-400 font-bold mb-1">Escolhidos</span>
                  <span className="text-2xl font-bold text-green-600">{gifts.filter(g => g.claimedBy).length}</span>
                </div>
                <div className="bg-white p-4 rounded-2xl border border-stone-200 shadow-sm">
                  <span className="block text-[10px] uppercase text-stone-400 font-bold mb-1">Disponíveis</span>
                  <span className="text-2xl font-bold text-pink-600">{gifts.filter(g => !g.claimedBy).length}</span>
                </div>
              </div>

              <div className="p-6 bg-white border-b border-stone-100 flex flex-wrap gap-2">
                <input 
                  type="text" 
                  value={newItemName}
                  onChange={(e) => setNewItemName(e.target.value)}
                  placeholder="Novo item (ex: Cafeteira)..."
                  className="flex-1 min-w-[200px] px-4 py-2 rounded-xl border border-stone-200 outline-none focus:ring-2 focus:ring-pink-500"
                />
                <button 
                  onClick={addGiftItem}
                  className="bg-stone-900 text-white px-6 py-2 rounded-xl hover:bg-stone-800 flex items-center gap-2 font-medium"
                >
                  <Plus size={18} /> Adicionar
                </button>
              </div>

              <div className="overflow-x-auto">
                <table className="w-full text-left">
                  <thead className="bg-stone-50 text-stone-500 text-[10px] uppercase font-bold tracking-widest">
                    <tr>
                      <th className="px-8 py-4">Presente</th>
                      <th className="px-8 py-4">Doador</th>
                      <th className="px-8 py-4">Data</th>
                      <th className="px-8 py-4 text-center">Ação</th>
                    </tr>
                  </thead>
                  <tbody className="divide-y divide-stone-100">
                    {gifts.map((gift) => (
                      <tr key={gift.id} className="hover:bg-pink-50/20 transition-colors">
                        <td className="px-8 py-4 font-semibold text-stone-900">{gift.name}</td>
                        <td className="px-8 py-4 font-medium text-stone-600">
                          {gift.claimedBy || <span className="text-stone-300">Aguardando...</span>}
                        </td>
                        <td className="px-8 py-4 text-xs text-stone-400">
                          {gift.claimedAt ? new Date(gift.claimedAt).toLocaleDateString('pt-BR') : '-'}
                        </td>
                        <td className="px-8 py-4 text-center">
                          <button 
                            onClick={() => deleteGift(gift.id)}
                            className="p-2 text-stone-300 hover:text-red-500 transition-colors"
                          >
                            <Trash2 size={16} />
                          </button>
                        </td>
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>
            </div>

            <div className="bg-blue-50 border border-blue-100 p-6 rounded-3xl">
              <h3 className="text-blue-900 font-bold flex items-center gap-2 mb-3">
                <Info size={20} /> Como usar os dados no Google Sheets?
              </h3>
              <p className="text-sm text-blue-800 leading-relaxed">
                Clique no botão <b>Exportar Planilha</b> acima. Um ficheiro <code>.csv</code> será descarregado. 
                Abra o seu <b>Google Planilhas</b>, vá a <i>Arquivo {' > '} Importar {' > '} Fazer Upload</i> e selecione o ficheiro. 
                Os nomes estarão todos organizados automaticamente!
              </p>
            </div>
          </div>
        )}

        <footer className="mt-12 text-center text-stone-400 text-xs pb-10">
          <Heart size={14} className="inline-block text-pink-400 fill-pink-400 mb-1" />
          <p>Feito para tornar o seu Chá de Cozinha inesquecível.</p>
        </footer>
      </div>
    </div>
  );
}
