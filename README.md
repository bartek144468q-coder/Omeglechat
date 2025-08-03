# Omeglechat
Omeglechat
import React, { useState, useRef, useEffect } from 'react';
import { Video, VideoOff, Mic, MicOff, SkipForward, Play, Pause, MessageCircle, Send, Users, Globe, Settings } from 'lucide-react';

const OmegleChat = () => {
  const [isVideoOn, setIsVideoOn] = useState(true);
  const [isAudioOn, setIsAudioOn] = useState(true);
  const [isConnected, setIsConnected] = useState(false);
  const [isPaused, setIsPaused] = useState(false);
  const [isSearching, setIsSearching] = useState(false);
  const [message, setMessage] = useState('');
  const [chatMessages, setChatMessages] = useState([]);
  const [onlineUsers, setOnlineUsers] = useState(8247);
  const [currentPartner, setCurrentPartner] = useState(null);

  const localVideoRef = useRef(null);
  const remoteVideoRef = useRef(null);

  // Symulacja partnerów
  const mockPartners = [
    { name: 'Anna', country: '🇵🇱 Polska', avatar: '👩' },
    { name: 'Marco', country: '🇮🇹 Włochy', avatar: '👨' },
    { name: 'Emma', country: '🇬🇧 Wielka Brytania', avatar: '👩‍🦰' },
    { name: 'Hans', country: '🇩🇪 Niemcy', avatar: '👨‍🦲' },
    { name: 'Maria', country: '🇪🇸 Hiszpania', avatar: '👩‍🦱' }
  ];

  useEffect(() => {
    // Aktualizacja liczby użytkowników online
    const interval = setInterval(() => {
      setOnlineUsers(prev => prev + Math.floor(Math.random() * 10) - 5);
    }, 5000);

    return () => clearInterval(interval);
  }, []);

  const startChat = () => {
    setIsSearching(true);
    setIsConnected(false);
    setChatMessages([]);
    
    // Symulacja wyszukiwania partnera
    setTimeout(() => {
      const randomPartner = mockPartners[Math.floor(Math.random() * mockPartners.length)];
      setCurrentPartner(randomPartner);
      setIsConnected(true);
      setIsSearching(false);
      setIsPaused(false);
      
      // Dodaj wiadomość powitalną
      setChatMessages([{
        id: 1,
        sender: 'system',
        text: `Połączono z ${randomPartner.name} z ${randomPartner.country}`,
        time: new Date().toLocaleTimeString()
      }]);
    }, 2000);
  };

  const skipPartner = () => {
    if (isConnected) {
      setChatMessages(prev => [...prev, {
        id: Date.now(),
        sender: 'system',
        text: 'Partner został pominięty. Szukanie nowego partnera...',
        time: new Date().toLocaleTimeString()
      }]);
    }
    startChat();
  };

  const stopChat = () => {
    setIsConnected(false);
    setIsSearching(false);
    setIsPaused(false);
    setCurrentPartner(null);
    setChatMessages([]);
  };

  const pauseChat = () => {
    setIsPaused(!isPaused);
    if (!isPaused) {
      setChatMessages(prev => [...prev, {
        id: Date.now(),
        sender: 'system',
        text: 'Rozmowa została wstrzymana',
        time: new Date().toLocaleTimeString()
      }]);
    }
  };

  const sendMessage = (e) => {
    e.preventDefault();
    if (message.trim() && isConnected && !isPaused) {
      setChatMessages(prev => [...prev, {
        id: Date.now(),
        sender: 'you',
        text: message,
        time: new Date().toLocaleTimeString()
      }]);
      
      // Symulacja odpowiedzi partnera
      setTimeout(() => {
        const responses = [
          'Cześć! Jak się masz?',
          'Skąd jesteś?',
          'Miło Cię poznać! 😊',
          'Co robisz w wolnym czasie?',
          'Świetnie! A Ty?',
          'Bardzo ciekawe!'
        ];
        const randomResponse = responses[Math.floor(Math.random() * responses.length)];
        
        setChatMessages(prev => [...prev, {
          id: Date.now() + 1,
          sender: 'partner',
          text: randomResponse,
          time: new Date().toLocaleTimeString()
        }]);
      }, 1000 + Math.random() * 2000);
      
      setMessage('');
    }
  };

  return (
    <div className="min-h-screen bg-black">
      {/* Header */}
      <header className="bg-gray-900 border-b border-gray-700">
        <div className="container mx-auto px-4 py-3 flex items-center justify-between">
          <div className="flex items-center space-x-3">
            <div className="w-10 h-10 bg-gradient-to-r from-orange-500 to-red-500 rounded-lg flex items-center justify-center">
              <Video className="w-6 h-6 text-white" />
            </div>
            <h1 className="text-2xl font-bold text-white">OmegleChat</h1>
          </div>
          
                      <div className="flex items-center space-x-6 text-gray-300">
            <div className="flex items-center space-x-1">
              <Users className="w-4 h-4" />
              <span className="text-sm">{onlineUsers.toLocaleString()} online</span>
            </div>
            <Settings className="w-5 h-5 cursor-pointer hover:text-white" />
          </div>
        </div>
      </header>

      <div className="container mx-auto px-4 py-6">
        <div className="grid lg:grid-cols-3 gap-6">
          {/* Video Section */}
          <div className="lg:col-span-2">
            <div className="bg-gray-900 rounded-2xl p-6 border border-gray-700">
              {/* Partner Info */}
              {currentPartner && (
                <div className="mb-4 flex items-center justify-between">
                  <div className="flex items-center space-x-3">
                    <span className="text-2xl">{currentPartner.avatar}</span>
                    <div>
                      <h3 className="text-white font-semibold">{currentPartner.name}</h3>
                      <p className="text-gray-400 text-sm">{currentPartner.country}</p>
                    </div>
                  </div>
                  {isConnected && (
                    <div className="flex items-center space-x-2">
                      <div className="w-2 h-2 bg-green-400 rounded-full animate-pulse"></div>
                      <span className="text-green-400 text-sm">Połączony</span>
                    </div>
                  )}
                </div>
              )}

              {/* Video Grid */}
              <div className="grid grid-cols-1 md:grid-cols-2 gap-4 mb-6">
                {/* Remote Video */}
                <div className="relative bg-gray-800 rounded-xl overflow-hidden aspect-video">
                  {isSearching ? (
                    <div className="absolute inset-0 flex items-center justify-center">
                      <div className="text-center">
                        <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-white mx-auto mb-4"></div>
                        <p className="text-white">Szukanie partnera...</p>
                      </div>
                    </div>
                  ) : isConnected ? (
                    <div className="absolute inset-0 flex items-center justify-center">
                      <div className="text-center">
                        <span className="text-6xl mb-4 block">{currentPartner?.avatar}</span>
                        {isPaused && (
                          <div className="bg-black/50 rounded-lg p-2">
                            <Pause className="w-6 h-6 text-white mx-auto" />
                            <p className="text-white text-sm mt-1">Wstrzymano</p>
                          </div>
                        )}
                      </div>
                    </div>
                  ) : (
                    <div className="absolute inset-0 flex items-center justify-center">
                      <p className="text-gray-400">Brak połączenia</p>
                    </div>
                  )}
                  <div className="absolute top-2 left-2 bg-black/50 rounded px-2 py-1">
                    <span className="text-white text-xs">Partner</span>
                  </div>
                </div>

                {/* Local Video */}
                <div className="relative bg-gray-900 rounded-xl overflow-hidden aspect-video">
                  <div className="absolute inset-0 flex items-center justify-center">
                    <div className="text-center">
                      <span className="text-6xl mb-4 block">👤</span>
                      {!isVideoOn && (
                        <div className="bg-black/50 rounded-lg p-2">
                          <VideoOff className="w-6 h-6 text-white mx-auto" />
                          <p className="text-white text-sm mt-1">Kamera wyłączona</p>
                        </div>
                      )}
                    </div>
                  </div>
                  <div className="absolute top-2 left-2 bg-black/50 rounded px-2 py-1">
                    <span className="text-white text-xs">Ty</span>
                  </div>
                </div>
              </div>

              {/* Controls */}
              <div className="flex justify-center space-x-4">
                <button
                  onClick={() => setIsVideoOn(!isVideoOn)}
                  className={`p-3 rounded-full ${isVideoOn ? 'bg-gray-700 hover:bg-gray-600' : 'bg-red-600 hover:bg-red-700'} transition-colors`}
                >
                  {isVideoOn ? <Video className="w-5 h-5 text-white" /> : <VideoOff className="w-5 h-5 text-white" />}
                </button>
                
                <button
                  onClick={() => setIsAudioOn(!isAudioOn)}
                  className={`p-3 rounded-full ${isAudioOn ? 'bg-gray-700 hover:bg-gray-600' : 'bg-red-600 hover:bg-red-700'} transition-colors`}
                >
                  {isAudioOn ? <Mic className="w-5 h-5 text-white" /> : <MicOff className="w-5 h-5 text-white" />}
                </button>

                <button
                  onClick={pauseChat}
                  disabled={!isConnected}
                  className="p-3 rounded-full bg-yellow-600 hover:bg-yellow-700 disabled:bg-gray-600 transition-colors"
                >
                  {isPaused ? <Play className="w-5 h-5 text-white" /> : <Pause className="w-5 h-5 text-white" />}
                </button>

                <button
                  onClick={skipPartner}
                  disabled={isSearching}
                  className="p-3 rounded-full bg-blue-600 hover:bg-blue-700 disabled:bg-gray-600 transition-colors"
                >
                  <SkipForward className="w-5 h-5 text-white" />
                </button>
              </div>

              {/* Main Action Buttons */}
              <div className="flex justify-center space-x-4 mt-6">
                {!isConnected && !isSearching ? (
                  <button
                    onClick={startChat}
                    className="px-8 py-3 bg-gradient-to-r from-green-500 to-emerald-600 text-white rounded-full font-semibold hover:from-green-600 hover:to-emerald-700 transition-all transform hover:scale-105"
                  >
                    <Play className="w-5 h-5 inline mr-2" />
                    Rozpocznij Chat
                  </button>
                ) : (
                  <button
                    onClick={stopChat}
                    className="px-8 py-3 bg-gradient-to-r from-red-500 to-pink-600 text-white rounded-full font-semibold hover:from-red-600 hover:to-pink-700 transition-all transform hover:scale-105"
                  >
                    Zatrzymaj Chat
                  </button>
                )}
              </div>
            </div>
          </div>

          {/* Chat Section */}
          <div className="bg-gray-900 rounded-2xl border border-gray-700 flex flex-col h-96 lg:h-auto">
            <div className="p-4 border-b border-gray-700">
              <h3 className="text-white font-semibold flex items-center">
                <MessageCircle className="w-5 h-5 mr-2" />
                Chat
              </h3>
            </div>

            <div className="flex-1 p-4 overflow-y-auto space-y-3">
              {chatMessages.map((msg) => (
                <div key={msg.id} className={`${
                  msg.sender === 'you' ? 'text-right' : 
                  msg.sender === 'system' ? 'text-center' : 'text-left'
                }`}>
                  <div className={`inline-block px-3 py-2 rounded-lg text-sm ${
                    msg.sender === 'you' ? 'bg-blue-600 text-white' :
                    msg.sender === 'system' ? 'bg-gray-600 text-white' :
                    'bg-gray-700 text-white'
                  }`}>
                    {msg.text}
                  </div>
                  <div className="text-xs text-gray-500 mt-1">{msg.time}</div>
                </div>
              ))}
            </div>

            <div className="p-4 border-t border-gray-700">
              <div className="flex space-x-2">
                <input
                  type="text"
                  value={message}
                  onChange={(e) => setMessage(e.target.value)}
                  placeholder={isConnected && !isPaused ? "Napisz wiadomość..." : "Połącz się, aby pisać"}
                  disabled={!isConnected || isPaused}
                  onKeyPress={(e) => {
                    if (e.key === 'Enter') {
                      sendMessage(e);
                    }
                  }}
                  className="flex-1 bg-gray-800 border border-gray-600 rounded-lg px-3 py-2 text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-blue-500 disabled:opacity-50"
                />
                <button
                  onClick={sendMessage}
                  disabled={!message.trim() || !isConnected || isPaused}
                  className="p-2 bg-blue-600 rounded-lg hover:bg-blue-700 disabled:bg-gray-600 transition-colors"
                >
                  <Send className="w-4 h-4 text-white" />
                </button>
              </div>
            </div>
          </div>
        </div>

        {/* Features */}
        <div className="mt-8 grid md:grid-cols-3 gap-6">
          <div className="bg-gray-900 rounded-xl p-6 border border-gray-700 text-center">
            <Globe className="w-12 h-12 text-blue-400 mx-auto mb-4" />
            <h3 className="text-white font-semibold mb-2">Globalne Połączenia</h3>
            <p className="text-gray-400 text-sm">Rozmawiaj z ludźmi z całego świata</p>
          </div>
          
          <div className="bg-gray-900 rounded-xl p-6 border border-gray-700 text-center">
            <Video className="w-12 h-12 text-green-400 mx-auto mb-4" />
            <h3 className="text-white font-semibold mb-2">HD Video Chat</h3>
            <p className="text-gray-400 text-sm">Crystal clear video rozmowy</p>
          </div>
          
          <div className="bg-gray-900 rounded-xl p-6 border border-gray-700 text-center">
            <Users className="w-12 h-12 text-purple-400 mx-auto mb-4" />
            <h3 className="text-white font-semibold mb-2">Bezpieczne Środowisko</h3>
            <p className="text-gray-400 text-sm">Moderowane rozmowy dla Twojego bezpieczeństwa</p>
          </div>
        </div>
      </div>
    </div>
  );
};

export default OmegleChat;
(main)
