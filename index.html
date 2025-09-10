<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Work Management System</title>
    <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f3f4f6;
            color: #111827;
        }
        .dark body {
            background-color: #111827;
            color: #f3f4f6;
        }
        .scrollbar-hidden::-webkit-scrollbar {
            display: none;
        }
        .scrollbar-hidden {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-gray-100 dark:bg-gray-900 text-gray-900 dark:text-white">
    <div id="root"></div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInWithCustomToken, signInAnonymously, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, collection, addDoc, onSnapshot, query, setDoc, serverTimestamp, getDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";
        
        // This script block must be run before the React script
        window.firebase = {
            initializeApp,
            getAuth,
            signInWithCustomToken,
            signInAnonymously,
            onAuthStateChanged,
            getFirestore,
            doc,
            collection,
            addDoc,
            onSnapshot,
            query,
            setDoc,
            serverTimestamp,
            getDoc
        };

        window.__app_id = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        window.__firebase_config = typeof __firebase_config !== 'undefined' ? __firebase_config : '{}';
        window.__initial_auth_token = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;
    </script>
    
    <script type="text/babel">
        const { useState, useEffect } = React;
        const {
            initializeApp,
            getAuth,
            signInWithCustomToken,
            signInAnonymously,
            onAuthStateChanged,
            getFirestore,
            doc,
            collection,
            addDoc,
            onSnapshot,
            query,
            setDoc,
            serverTimestamp,
            getDoc
        } = window.firebase;

        const App = () => {
            const [activeTab, setActiveTab] = useState('dashboard');
            const [tasks, setTasks] = useState([]);
            const [users, setUsers] = useState([]);
            const [isSidebarOpen, setIsSidebarOpen] = useState(false);
            const [db, setDb] = useState(null);
            const [auth, setAuth] = useState(null);
            const [userId, setUserId] = useState(null);
            const [isAuthReady, setIsAuthReady] = useState(false);
            const [authError, setAuthError] = useState(null);

            useEffect(() => {
                const appId = window.__app_id;
                const firebaseConfig = JSON.parse(window.__firebase_config);
                const initialAuthToken = window.__initial_auth_token;

                const app = initializeApp(firebaseConfig);
                const firestoreDb = getFirestore(app);
                const firebaseAuth = getAuth(app);

                setDb(firestoreDb);
                setAuth(firebaseAuth);

                const authenticateUser = async () => {
                    try {
                        await signInWithCustomToken(firebaseAuth, initialAuthToken);
                        setAuthError(null);
                    } catch (error) {
                        console.error("Firebase authentication error. Attempting anonymous sign-in...", error);
                        setAuthError("Failed to authenticate with provided token. This is likely a network issue (e.g., VPN, ad-blocker) or a firewall blocking Firebase. Please check your connection or try again.");
                        await signInAnonymously(firebaseAuth);
                    }
                };
                authenticateUser();

                const unsubscribeAuth = onAuthStateChanged(firebaseAuth, async (user) => {
                    if (user) {
                        setUserId(user.uid);
                        const userDocRef = doc(firestoreDb, `/artifacts/${appId}/public/data/users`, user.uid);
                        const userDoc = await getDoc(userDocRef);
                        if (!userDoc.exists()) {
                            const shortId = user.uid.substring(0, 6);
                            await setDoc(userDocRef, {
                                name: `Customer-${shortId}`,
                                role: 'Customer',
                                createdAt: serverTimestamp(),
                            });
                        }
                    } else {
                        setUserId(null);
                    }
                    setIsAuthReady(true);
                });

                return () => {
                    unsubscribeAuth();
                };
            }, []);

            useEffect(() => {
                if (db && userId) {
                    const appId = window.__app_id;
                    const unsubscribeUsers = onSnapshot(collection(db, `/artifacts/${appId}/public/data/users`), (snapshot) => {
                        const usersData = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
                        setUsers(usersData);
                    });
                    
                    const unsubscribeTasks = onSnapshot(collection(db, `/artifacts/${appId}/public/data/tasks`), (snapshot) => {
                        const tasksData = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
                        setTasks(tasksData);
                    });

                    return () => {
                        unsubscribeUsers();
                        unsubscribeTasks();
                    };
                }
            }, [db, userId]);

            const getPriorityColor = (priority) => {
                switch (priority) {
                    case 'High':
                        return 'bg-red-500';
                    case 'Medium':
                        return 'bg-yellow-500';
                    case 'Low':
                        return 'bg-green-500';
                    default:
                        return 'bg-gray-400';
                }
            };

            const getStatusColor = (status) => {
                switch (status) {
                    case 'To Do':
                        return 'bg-gray-200 text-gray-800';
                    case 'In Progress':
                        return 'bg-blue-200 text-blue-800';
                    case 'Completed':
                        return 'bg-green-200 text-green-800';
                    default:
                        return 'bg-gray-200 text-gray-800';
                }
            };
            
            const handleTabClick = (tabName) => {
                setActiveTab(tabName);
                setIsSidebarOpen(false);
            };

            const renderContent = () => {
                if (authError) {
                    return (
                        <div className="flex items-center justify-center h-full p-4">
                            <div className="bg-red-100 dark:bg-red-900 border border-red-400 dark:border-red-600 text-red-700 dark:text-red-300 px-4 py-3 rounded relative shadow-lg">
                                <strong className="font-bold">Authentication Error!</strong>
                                <span className="block sm:inline mt-2 sm:mt-0"> {authError}</span>
                                <p className="mt-2 text-sm">Please check your network connection, disable any VPNs or ad-blockers, and try reloading the page.</p>
                            </div>
                        </div>
                    );
                }

                if (!isAuthReady) {
                    return (
                        <div className="flex items-center justify-center h-full">
                            <div className="text-center">
                                <p className="text-xl font-semibold">Loading...</p>
                            </div>
                        </div>
                    );
                }
                
                switch (activeTab) {
                    case 'dashboard':
                        return <Dashboard tasks={tasks} users={users} />;
                    case 'tasks':
                        return <TaskManagement tasks={tasks} setTasks={setTasks} getStatusColor={getStatusColor} getPriorityColor={getPriorityColor} db={db} userId={userId} />;
                    case 'team':
                        return <TeamCollaboration userId={userId} db={db} users={users} />;
                    case 'settings':
                        return <Settings />;
                    default:
                        return <Dashboard tasks={tasks} users={users} />;
                }
            };

            const currentAppId = window.__app_id;
            const currentUser = users.find(user => user.id === userId);

            return (
                <div className="flex flex-col lg:flex-row h-screen bg-gray-100 dark:bg-gray-900 text-gray-900 dark:text-white font-sans">
                    <div className="lg:hidden p-4 flex justify-between items-center bg-white dark:bg-gray-800 shadow-md">
                        <h1 className="text-xl font-bold text-blue-600 dark:text-blue-400">WorkFlow UG</h1>
                        <button onClick={() => setIsSidebarOpen(!isSidebarOpen)} className="p-2 rounded-lg text-gray-600 dark:text-gray-300 hover:bg-gray-200 dark:hover:bg-gray-700">
                            <svg className="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M4 6h16M4 12h16m-7 6h7" />
                            </svg>
                        </button>
                    </div>

                    <aside className={`fixed inset-y-0 left-0 transform ${isSidebarOpen ? 'translate-x-0' : '-translate-x-full'} lg:relative lg:translate-x-0 transition-transform duration-300 ease-in-out w-64 bg-white dark:bg-gray-800 shadow-xl z-20 flex flex-col`}>
                        <div className="p-6">
                            <h1 className="text-3xl font-bold text-blue-600 dark:text-blue-400 mb-6">WorkFlow UG</h1>
                            <nav className="space-y-2">
                                <SidebarItem label="Dashboard" icon="M3 12h18M3 6h18M3 18h18" isActive={activeTab === 'dashboard'} onClick={() => handleTabClick('dashboard')} />
                                <SidebarItem label="My Tasks" icon="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2m-4 5l-4 4m0 0l4 4m-4-4h18" isActive={activeTab === 'tasks'} onClick={() => handleTabClick('tasks')} />
                                <SidebarItem label="Team" icon="M17 20h-5v-2a3 3 0 00-3-3H9a3 3 0 00-3 3v2H1v-2a5 5 0 015-5h8a5 5 0 015 5v2zM12 12a4 4 0 100-8 4 4 0 000 8z" isActive={activeTab === 'team'} onClick={() => handleTabClick('team')} />
                                <SidebarItem label="Settings" icon="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" isActive={activeTab === 'settings'} onClick={() => handleTabClick('settings')} />
                            </nav>
                        </div>
                        <div className="p-4 mt-auto">
                            <div className="flex items-center space-x-3 p-3 rounded-lg bg-gray-200 dark:bg-gray-700">
                                <div className="w-10 h-10 rounded-full bg-blue-500 flex items-center justify-center text-white font-bold">
                                    {currentUser ? currentUser.name[0] : 'U'}
                                </div>
                                <div>
                                    <div className="font-semibold text-sm">{currentUser ? currentUser.name : 'Unknown User'}</div>
                                    <div className="text-xs text-gray-500 dark:text-gray-400">
                                        {currentUser ? currentUser.role : 'Unknown Role'}
                                    </div>
                                    {userId && (
                                        <div className="text-xs text-gray-400 dark:text-gray-500 mt-1">
                                            User ID: <span className="text-[10px] truncate">{userId}</span>
                                        </div>
                                    )}
                                </div>
                            </div>
                            <div className="mt-4 p-3 bg-blue-100 dark:bg-blue-900 rounded-lg text-xs text-blue-800 dark:text-blue-300">
                                Shareable App ID: <span className="font-bold">{currentAppId}</span>
                            </div>
                        </div>
                    </aside>

                    <main className="flex-1 p-4 md:p-8 overflow-y-auto">
                        {renderContent()}
                    </main>
                </div>
            );
        };

        const SidebarItem = ({ label, icon, isActive, onClick }) => {
            return (
                <button
                    onClick={onClick}
                    className={`w-full flex items-center space-x-4 p-3 rounded-lg transition-colors duration-200
                        ${isActive
                            ? 'bg-blue-600 text-white shadow-md'
                            : 'text-gray-600 dark:text-gray-300 hover:bg-gray-200 dark:hover:bg-gray-700'
                        }`}
                >
                    <svg className="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d={icon} />
                    </svg>
                    <span className="font-medium text-sm">{label}</span>
                </button>
            );
        };

        const SectionContainer = ({ title, children }) => (
            <div className="bg-white dark:bg-gray-800 rounded-xl p-6 shadow-lg mb-6">
                <h3 className="text-xl font-bold mb-4">{title}</h3>
                {children}
            </div>
        );

        const MetricCard = ({ title, value }) => (
            <div className="bg-white dark:bg-gray-800 rounded-xl p-6 shadow-lg text-center">
                <h3 className="text-sm font-medium text-gray-500 dark:text-gray-400">{title}</h3>
                <p className="mt-2 text-3xl font-bold text-blue-600 dark:text-blue-400">{value}</p>
            </div>
        );

        const Dashboard = ({ tasks, users }) => {
            const completedTasks = tasks.filter(task => task.status === 'Completed').length;
            const totalTasks = tasks.length;
            const completionRate = totalTasks > 0 ? ((completedTasks / totalTasks) * 100).toFixed(0) : 0;
            const upcomingTasks = tasks.filter(t => t.status !== 'Completed').sort((a, b) => new Date(a.dueDate) - new Date(b.dueDate)).slice(0, 3);
            const totalUsers = users.length > 0 ? users.length : 1;
            
            return (
                <section>
                    <h2 className="text-2xl md:text-3xl font-bold mb-6">Dashboard</h2>
                    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
                        <MetricCard title="Total Tasks" value={totalTasks} />
                        <MetricCard title="Tasks Completed" value={completedTasks} />
                        <MetricCard title="Completion Rate" value={`${completionRate}%`} />
                        <MetricCard title="Team Members" value={totalUsers} />
                    </div>

                    <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
                        <div className="lg:col-span-2">
                            <SectionContainer title="Upcoming Deadlines">
                                <ul className="divide-y divide-gray-200 dark:divide-gray-700">
                                    {upcomingTasks.length > 0 ? (
                                        upcomingTasks.map(task => (
                                            <li key={task.id} className="py-4 flex items-center justify-between">
                                                <div>
                                                    <h4 className="font-semibold">{task.title}</h4>
                                                    <p className="text-sm text-gray-500 dark:text-gray-400">Due: {task.dueDate}</p>
                                                </div>
                                                <span className="text-xs font-semibold px-2 py-1 rounded-full bg-blue-100 text-blue-800 dark:bg-blue-900 dark:text-blue-200">{task.status}</span>
                                            </li>
                                        ))
                                    ) : (
                                        <p className="text-center text-gray-500 dark:text-gray-400 italic">No tasks scheduled yet.</p>
                                    )}
                                </ul>
                            </SectionContainer>
                        </div>
                        <div>
                            <SectionContainer title="Team Activity">
                                <p className="text-center text-gray-500 dark:text-gray-400 italic">
                                    (Team activity will be shown here once users are added and authenticated.)
                                </p>
                            </SectionContainer>
                        </div>
                    </div>
                </section>
            );
        };

        const TaskManagement = ({ tasks, getStatusColor, getPriorityColor, db, userId }) => {
            const [newTaskTitle, setNewTaskTitle] = useState('');
            const [newTaskPriority, setNewTaskPriority] = useState('Medium');
            const [columns, setColumns] = useState({});

            useEffect(() => {
                setColumns({
                    'To Do': tasks.filter(t => t.status === 'To Do'),
                    'In Progress': tasks.filter(t => t.status === 'In Progress'),
                    'Completed': tasks.filter(t => t.status === 'Completed'),
                });
            }, [tasks]);

            const onDragStart = (e, taskId, status) => {
                e.dataTransfer.setData("taskId", taskId);
                e.dataTransfer.setData("status", status);
            };

            const onDragOver = (e) => {
                e.preventDefault();
            };

            const onDrop = async (e, newStatus) => {
                const taskId = e.dataTransfer.getData("taskId");
                if (db && userId && taskId) {
                    const appId = window.__app_id;
                    const taskRef = doc(db, `/artifacts/${appId}/public/data/tasks`, taskId);
                    await setDoc(taskRef, { status: newStatus }, { merge: true });
                }
            };

            const handleAddTask = async () => {
                if (newTaskTitle.trim() === '' || !db || !userId) return;
                const appId = window.__app_id;
                try {
                    await addDoc(collection(db, `/artifacts/${appId}/public/data/tasks`), {
                        title: newTaskTitle,
                        status: 'To Do',
                        assignedTo: userId,
                        priority: newTaskPriority,
                        createdAt: serverTimestamp(),
                    });
                    setNewTaskTitle('');
                    setNewTaskPriority('Medium');
                } catch (e) {
                    console.error("Error adding task: ", e);
                }
            };
            
            const deleteTask = async (taskId) => {
                // This is a placeholder for a delete function
                console.log("Delete functionality is not yet implemented.");
            };
            
            const handleTaskEdit = async (taskId, newTitle) => {
                console.log("Edit functionality is not yet implemented.");
            }

            return (
                <section>
                    <h2 className="text-2xl md:text-3xl font-bold mb-6">My Tasks</h2>
                    <SectionContainer title="Add New Task">
                        <div className="flex flex-col md:flex-row gap-4 mb-4">
                            <input
                                type="text"
                                className="flex-1 p-2 rounded-lg bg-gray-200 dark:bg-gray-700 border-2 border-gray-300 dark:border-gray-600 focus:outline-none focus:border-blue-500"
                                placeholder="Enter a new task title..."
                                value={newTaskTitle}
                                onChange={(e) => setNewTaskTitle(e.target.value)}
                                onKeyDown={(e) => { if (e.key === 'Enter') handleAddTask(); }}
                            />
                            <select
                                className="p-2 rounded-lg bg-gray-200 dark:bg-gray-700 border-2 border-gray-300 dark:border-gray-600 focus:outline-none focus:border-blue-500"
                                value={newTaskPriority}
                                onChange={(e) => setNewTaskPriority(e.target.value)}
                            >
                                <option value="High">High</option>
                                <option value="Medium">Medium</option>
                                <option value="Low">Low</option>
                            </select>
                            <button onClick={handleAddTask} className="bg-blue-600 text-white font-semibold py-2 px-4 rounded-lg hover:bg-blue-700 transition-colors">
                                Add Task
                            </button>
                        </div>
                    </SectionContainer>
                    <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
                        {['To Do', 'In Progress', 'Completed'].map(status => (
                            <div
                                key={status}
                                className="bg-gray-200 dark:bg-gray-800 rounded-xl p-4 shadow-inner min-h-[300px]"
                                onDragOver={onDragOver}
                                onDrop={(e) => onDrop(e, status)}
                            >
                                <h3 className="font-bold text-lg mb-4">{status}</h3>
                                <div className="space-y-4">
                                    {columns[status]?.map(task => (
                                        <div
                                            key={task.id}
                                            draggable
                                            onDragStart={(e) => onDragStart(e, task.id, task.status)}
                                            className="bg-white dark:bg-gray-700 p-4 rounded-lg shadow-md cursor-grab active:cursor-grabbing transform transition-transform hover:scale-105"
                                        >
                                            <div className="flex justify-between items-center mb-2">
                                                <h4 className="font-semibold text-sm">{task.title}</h4>
                                                <span className={`text-xs font-bold px-2 py-1 rounded-full ${getPriorityColor(task.priority)} text-white`}>{task.priority}</span>
                                            </div>
                                            <p className="text-xs text-gray-500 dark:text-gray-400">Assigned to: {task.assignedTo}</p>
                                        </div>
                                    ))}
                                    {columns[status]?.length === 0 && (
                                        <p className="text-center text-sm text-gray-500 dark:text-gray-400 italic">Drag tasks here or add a new one.</p>
                                    )}
                                </div>
                            </div>
                        ))}
                    </div>
                </section>
            );
        };

        const TeamCollaboration = ({ userId, db, users }) => {
            const [messages, setMessages] = useState([]);
            const [newMessage, setNewMessage] = useState('');
            const [sharedNotes, setSharedNotes] = useState('');
            const [newMemberName, setNewMemberName] = useState('');
            
            useEffect(() => {
                if (db && userId) {
                    const appId = window.__app_id;
                    const q = query(collection(db, `/artifacts/${appId}/public/data/chat_messages`));
                    const unsubscribe = onSnapshot(q, (snapshot) => {
                        const newMessages = [];
                        snapshot.forEach((doc) => {
                            newMessages.push({ id: doc.id, ...doc.data() });
                        });
                        newMessages.sort((a, b) => (a.timestamp?.toMillis() || 0) - (b.timestamp?.toMillis() || 0));
                        setMessages(newMessages);
                    });
                    return () => unsubscribe();
                }
            }, [db, userId]);

            useEffect(() => {
                if (db && userId) {
                    const appId = window.__app_id;
                    const docRef = doc(db, `/artifacts/${appId}/public/data/shared_notes`, 'notes_doc');
                    const unsubscribe = onSnapshot(docRef, (docSnap) => {
                        if (docSnap.exists()) {
                            setSharedNotes(docSnap.data().notes);
                        } else {
                            setSharedNotes('');
                        }
                    });
                    return () => unsubscribe();
                }
            }, [db, userId]);

            const handleSendMessage = async () => {
                if (newMessage.trim() === '' || !db || !userId) return;
                const appId = window.__app_id;
                try {
                    await addDoc(collection(db, `/artifacts/${appId}/public/data/chat_messages`), {
                        text: newMessage,
                        authorId: userId,
                        timestamp: serverTimestamp(),
                    });
                    setNewMessage('');
                } catch (e) {
                    console.error("Error adding document: ", e);
                }
            };

            const handleNotesChange = (e) => {
                setSharedNotes(e.target.value);
                updateSharedNotes(e.target.value);
            };
            
            const updateSharedNotes = async (text) => {
                if (!db || !userId) return;
                const appId = window.__app_id;
                const docRef = doc(db, `/artifacts/${appId}/public/data/shared_notes`, 'notes_doc');
                try {
                    await setDoc(docRef, { notes: text }, { merge: true });
                } catch (e) {
                    console.error("Error updating document: ", e);
                }
            };
            
            const handleAddMember = async () => {
                if (newMemberName.trim() === '' || !db || !userId) return;
                const appId = window.__app_id;
                const newUserId = `user-${Date.now()}`;
                try {
                    await setDoc(doc(db, `/artifacts/${appId}/public/data/users`, newUserId), {
                        name: newMemberName,
                        role: 'Team Member',
                        createdAt: serverTimestamp(),
                    });
                    setNewMemberName('');
                } catch (e) {
                    console.error("Error adding document: ", e);
                }
            };

            const getAuthorName = (authorId) => {
                const user = users.find(u => u.id === authorId);
                return user ? user.name : 'Unknown User';
            };

            const getAuthorRole = (authorId) => {
                const user = users.find(u => u.id === authorId);
                return user ? user.role : 'Unknown Role';
            };

            const getInitials = (authorId) => {
                const name = getAuthorName(authorId);
                return name.charAt(0).toUpperCase();
            };

            return (
                <section>
                    <h2 className="text-2xl md:text-3xl font-bold mb-6">Team Collaboration</h2>
                    
                    <SectionContainer title="Team Members">
                        <div className="flex flex-col md:flex-row gap-4 mb-4">
                            <input
                                type="text"
                                className="flex-1 p-2 rounded-lg bg-gray-200 dark:bg-gray-700 border-2 border-gray-300 dark:border-gray-600 focus:outline-none focus:border-blue-500"
                                placeholder="Enter new member's name..."
                                value={newMemberName}
                                onChange={(e) => setNewMemberName(e.target.value)}
                                onKeyDown={(e) => { if (e.key === 'Enter') handleAddMember(); }}
                            />
                            <button onClick={handleAddMember} className="bg-blue-600 text-white font-semibold py-2 px-4 rounded-lg hover:bg-blue-700 transition-colors">
                                Add Team Member
                            </button>
                        </div>
                        <ul className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
                            {users.map(member => (
                                <li key={member.id} className="flex items-center space-x-3 p-3 rounded-lg bg-gray-100 dark:bg-gray-700">
                                    <div className="relative">
                                        <div className="w-10 h-10 rounded-full bg-blue-500 flex items-center justify-center text-white font-bold">
                                            {getInitials(member.id)}
                                        </div>
                                    </div>
                                    <div>
                                        <div className="font-semibold text-sm">{member.name}</div>
                                        <div className="text-xs text-gray-500 dark:text-gray-400">{member.role}</div>
                                    </div>
                                </li>
                            ))}
                        </ul>
                    </SectionContainer>

                    <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
                        <SectionContainer title="Team Chat">
                            <div className="flex flex-col h-96">
                                <div className="flex-1 overflow-y-auto p-4 space-y-4 rounded-t-lg bg-gray-100 dark:bg-gray-700">
                                    {messages.map(msg => (
                                        <div key={msg.id} className={`flex ${msg.authorId === userId ? 'justify-end' : 'justify-start'}`}>
                                            <div className={`p-3 rounded-xl max-w-[80%] ${msg.authorId === userId ? 'bg-blue-500 text-white' : 'bg-gray-200 dark:bg-gray-600 text-gray-800 dark:text-white'}`}>
                                                <span className="font-semibold text-xs mb-1 block">
                                                    {getAuthorName(msg.authorId)} ({getAuthorRole(msg.authorId)})
                                                </span>
                                                {msg.text}
                                            </div>
                                        </div>
                                    ))}
                                </div>
                                <div className="flex items-center p-4 bg-white dark:bg-gray-800 rounded-b-lg border-t dark:border-gray-700">
                                    <input
                                        type="text"
                                        value={newMessage}
                                        onChange={(e) => setNewMessage(e.target.value)}
                                        onKeyDown={(e) => { if (e.key === 'Enter') handleSendMessage(); }}
                                        placeholder="Type a message..."
                                        className="flex-1 p-2 rounded-lg bg-gray-200 dark:bg-gray-700 border-2 border-gray-300 dark:border-gray-600 focus:outline-none focus:border-blue-500"
                                    />
                                    <button onClick={handleSendMessage} className="ml-2 p-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors">
                                        <svg className="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                            <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M5 12h14M12 5l7 7-7 7" />
                                        </svg>
                                    </button>
                                </div>
                            </div>
                        </SectionContainer>
                        
                        <SectionContainer title="Shared Notes">
                            <textarea
                                className="w-full h-full min-h-[400px] p-4 rounded-lg bg-gray-100 dark:bg-gray-700 border-2 border-gray-300 dark:border-gray-600 focus:outline-none focus:border-blue-500"
                                value={sharedNotes}
                                onChange={handleNotesChange}
                                placeholder="Start a collaborative document here..."
                            ></textarea>
                        </SectionContainer>

                    </div>
                </section>
            );
        };

        const Settings = () => {
            return (
                <section>
                    <h2 className="text-2xl md:text-3xl font-bold mb-6">Settings</h2>
                    <SectionContainer title="Account Settings">
                        <div className="space-y-4">
                            <div>
                                <label className="block text-sm font-medium">Username</label>
                                <input type="text" className="mt-1 block w-full rounded-lg bg-gray-200 dark:bg-gray-700 p-2 border border-gray-300 dark:border-gray-600" value="Fildaus Namuyiga" readOnly />
                            </div>
                            <div>
                                <label className="block text-sm font-medium">Email</label>
                                <input type="email" className="mt-1 block w-full rounded-lg bg-gray-200 dark:bg-gray-700 p-2 border border-gray-300 dark:border-gray-600" value="fildaus@example.com" readOnly />
                            </div>
                            <button className="bg-blue-600 text-white font-semibold py-2 px-4 rounded-lg hover:bg-blue-700 transition-colors">Update Profile</button>
                        </div>
                    </SectionContainer>
                    <SectionContainer title="AI-Driven Features">
                        <p className="text-center text-gray-500 dark:text-gray-400 italic">
                            (This section would be where you fine-tune the AI for task prioritization and predictive analytics. A full implementation would require a machine learning model integrated with the backend.)
                        </p>
                    </SectionContainer>
                </section>
            );
        };
        
        ReactDOM.render(<App />, document.getElementById('root'));

    </script>
</body>
</html>
