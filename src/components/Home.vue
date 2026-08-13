<template>
    <div class="min-h-screen bg-gradient-to-b from-green-50 to-white px-4 py-5 pb-5 flex flex-col gap-4 items-center box-border pb-24">
        
        <div 
            v-if="isLoading" 
            class="fixed inset-0 z-50 bg-white/80 backdrop-blur-sm flex items-center justify-center"
        >
            <div class="w-10 h-10 rounded-full border-4 border-green-200 border-t-green-500 animate-spin"></div>
        </div>

        <div class="w-full max-w-2xl flex flex-col gap-4">
            
            <Header 
                :activeTab="activeTab"
                @logout="logout"
                @copy-link="copyShareLink"    
            />

            <!-- 一覧タブ -->
            <template  v-if="activeTab === 'list'">

                <!-- グループ切り替え -->
                <div class="w-full bg-white rounded-2xl px-4 py-2 shadow-sm border border-gray-100 flex flex-col gap-2">
                    <label for="group-select" class="text-sm text-gray-500 font-medium mt-2 mb-2">
                        グループを選択（{{ userGroups.length }} 件）
                    </label>
                    <select 
                        id="group-select" 
                        v-model="groupId" 
                        @change="switchGroup($event.target.value)" 
                        class="w-full px-3 py-2 mb-3 rounded-xl border border-gray-200 bg-gray-50 text-sm focus:outline-none focus:border-green-400 focus:ring-2 focus:ring-green-100 transition"
                    >
                        <option value="" disabled>グループを選択してください</option>
                        <option 
                            v-for="group in userGroups"
                            :key="group.id"
                            :value="group.id"
                            :selected="group.id === groupId"
                        >
                            {{ group.name }}
                        </option>
                    </select>
                </div>

                <div class="w-full bg-white rounded-2xl px-4 py-3 shadow-sm border border-gray-100 flex items-center justify-between gap-2">
                    <!-- 件数表示 -->
                    <div class="flex items-center gap2">
                        <span class="text-lg  text-gray-500">残り</span>
                        <span class="text-lg font-black text-gray-600">{{ remainingCount }}</span>
                        <span class="text-lg  text-gray-500">件</span>
                    </div>

                    <!-- 完了済み表示・非表示トグルスイッチ -->
                    <button 
                        @click="toggleHide"
                        class="relative inline-flex items-center w-14 h-7 rounded-lg transition-colors duration-200 cursor-pointer border-none"
                        :class="hideComplete
                            ? 'bg-green-500'
                            : 'bg-gray-200'"
                    >
                        <span 
                            class="inline-block w-6 h-5 bg-white rounded-md shadow transform transition-transform duration-200"
                            :class="hideComplete ? 'translate-x-7' : 'translate-x-1'"
                        ></span>
                    </button>
                </div>

                <ShoppingList 
                    :items="items"
                    :hideComplete="hideComplete"
                    @delete-item="deleteItem"
                    @toggle-item="toggleItem"
                    @edit-memo="editMemo"
                    @edit-item="startEdit"
                />
            </template>
            
            <!-- 通知タブ -->
            <template v-if="activeTab === 'notification'">
                <div class="w-full bg-white rounded-2xl px-4 py-4 shadow-sm border border-gray-100 flex flex-col gap3">
                    <span class="text-base font-bold text-gray-900">🔔 お知らせ</span>
                    <div  
                        v-for="n in notifications"
                        :key="n.id"
                        class="text-sm text-gray-600 py-2.5 border-b border-gray-50 last:border-none"
                    >
                        {{ n.text }}
                    </div>
                    <div 
                        v-if="notifications.length === 0"
                        class="text-sm text-gray-400 text-center py-6"
                    >
                        お知らせはありません
                    </div>
                </div>
            </template>
            
            <!-- 設定タブ -->
            <template v-if="activeTab === 'settings'">
                <!-- ログインユーザー名表示 -->
                <div class="w-full bg-white rounded-2xl px-4 py-4 shadow-sm border border-gray-100 flex flex-col gap-1">
                    <div class="px-4 py-4 bg-green-50 rounded-xl">
                        <span class="text-xs text-gray-500">ログイン ユーザー</span>
                        <p class="text-base font-bold text-green-800">{{ userName }}</p>
                    </div>
                </div>

                <!-- グループ管理 -->
                <div class="w-full bg-white rounded-2xl px-4 py-4 shadow-sm border border-gray-100 flex flex-col gap-3">
                    <span class="text-sm font-bold text-gray-700">👥 グループ管理</span>

                    <!-- グループ作成 -->
                    <div class="flex gap-2">
                        <input 
                            v-model="newGroupName"
                            placeholder="新しいグループ名を入力"
                            class="flex-1 px-3 py-2 rounded-xl text-base text-gray-500 bg-green-50 border border-green-100 focus:outline-none focus:border-green-400 transition"
                        />
                        <button
                            @click="createNewGroup"
                            class="px-4 py-2 rounded-xl text-base font-bold text-white bg-gradient-to-r from-green-500 to-emerald-600 hover:opacity-90 shadow-md shadow-green-200 transition cursor-pointer whitespace-nowrap"
                        >
                            作成
                        </button>
                    </div>

                    <!-- グループ設定に遷移 -->
                    <select 
                        id="group-select" 
                        v-model="groupId" 
                        @change="switchGroup($event.target.value)" 
                        class="w-full px-3 py-2 rounded-xl border border-gray-200 bg-gray-50 text-sm focus:outline-none focus:border-green-400 focus:ring-2 focus:ring-green-100 transition"
                    >
                        <option value="" disabled>グループを選択してください</option>
                        <option 
                            v-for="group in userGroups"
                            :key="group.id"
                            :value="group.id"
                            :selected="group.id === groupId"
                        >
                            {{ group.name }}
                        </option>
                    </select>
                    <button 
                        @click="goGroupSetting"
                        class="w-full text-left px-4 py-2 mb-3 rounded-xl border border-gray-100 hover:bg-green-50 transition text-sm text-gray-700 flex items-center justify-between"
                    >
                        <span>現在のグループ設定（{{ groupName || '未設定' }}）</span>
                        <span class="text-gray-400">›</span>
                    </button>
                </div>

                <!-- 削除履歴 -->
                <div class="w-full bg-white rounded-2xl px-4 py-2 shadow-sm border border-gray-100 flex flex-col gap-3">
                    <span class="text-sm font-bold text-gray-700">🗑️ 削除履歴</span>
                    <button 
                        @click="openDeletePanel"
                        class="w-full text-left px-4 py-2 mb-3 rounded-xl border border-gray-100 hover:bg-green-50 transition text-sm text-gray-700 flex items-center justify-between"
                    >
                        <span>削除履歴・復元</span>
                        <span class="text-gray-400">›</span>
                    </button>
                </div>

                <!-- アカウント設定に遷移 -->
                <div class="w-full bg-white rounded-2xl px-4 py-2 shadow-sm border border-gray-100 flex flex-col gap-3">
                    <span class="text-sm font-bold text-gray-700">⚙ アカウント設定</span>
                    <button 
                        @click="goProfile"
                        class="w-full text-left px-4 py-2 mb-3 rounded-xl border border-gray-100 hover:bg-green-50 transition text-sm text-gray-700 flex items-center justify-between"
                    >
                        <span>プロフィール・アカウント設定</span>
                        <span class="text-gray-400">›</span>
                    </button>
                </div>
            </template>
        </div>

        <!-- アイテム追加ボタン（一覧タブのみ表示） -->
        <button 
            v-if="activeTab === 'list'"
            @click="showForm=true" 
            class="fixed right-5 bottom-20 z-[1000] flex items-center gap-2 h-14 px-4 rounded-full bg-gradient-to-r from-green-500 to-emerald-600 text-white font-bold shadow-green-300 hover:opacity-90 transition cursor-pointer md:rounded-xl md:h-12 md:px-5" 
            aria-label="アイテムを追加"
        >
            <span class="text-xl leading-none">＋</span>
            <span class="hidden md:inline text-sm">追加</span>
        </button>

        <AddItemForm 
            v-if="showForm"
            :editingItem="editingItem"
            @add-item="AddItem"
            @close="closeForm"
        />

        <!-- 削除履歴モーダル -->
        <div 
            v-if="showDeletedPanel"
            class="fixed inset-0 z-[9999] bg-black/40 backdrop-blur-sm flex items-center justify-center px-4"
            @click.self="showDeletedPanel = false"
        >
            <div class="bg-white rounded-2lx p-5 w-full max-w-md max-h-[70vh] overflow-y-auto shadow-xl flex flex-col gap-3">
                <div class="bg-white flex items-center justify-between">
                    <span class="text-base font-bold text-gray-900">🗑️ 削除履歴</span>
                    <button 
                        @click="showDeletedPanel = false"
                        class="text-gray-400 hover:text-gray-600 cursor-pointer bg-transparent border-none text-xl leading-none"
                    >
                        &times;
                    </button>
                </div>

                <div 
                    v-for="d in deleteItems"
                    :key="d.id"
                    class="flex items-center justify-between py-2.5 border-b border-gray-50 last:border-none gap-3"
                >
                    <div class="flex flex-col gap-0.5">
                        <span class="text-sm font-bold text-gray-800">{{ d.name }}</span>
                        <span class="text-xs text-gray-400">{{ d.category || '未分類' }} ・ {{ d.quantity }}個 ・ {{ d.deleteBy }}が削除</span>
                    </div>
                    <button 
                        @click="restoreItem(d)"
                        class="px-3 py-1.5 rounded-lg text-xs font-bold text-white bg-gradient-to-r from-green-500 to-emerald-600 hover:opacity-90 transition cursor-pointer whitespace-nowrap"
                    >
                        元に戻す
                    </button>
                </div>
                <div 
                    v-if="deleteItems.length === 0"
                    class="text-sm text-gray-400 text-center py-6"
                >
                    削除履歴はありません
                </div>
            </div>
        </div>

        <ToastMessage 
            :message="toastMessage"
            :visible="showToast"
        />

        <!-- ボトムナビ -->
        <BottomNav 
            :activeTab="activeTab"
            :hasUnread="hasUnread"
            @tab-change="onTabChange"
        />
    </div>
</template>

<script setup>
import { db, auth } from "../firebase"
import { useRoute, useRouter } from 'vue-router'
import { ref, watch, onMounted, computed } from 'vue'
import  {
    onAuthStateChanged,
    signOut,
} from "firebase/auth"
import {
    collection,
    addDoc,
    deleteDoc,
    doc,
    updateDoc,
    onSnapshot,
    setDoc,
    getDoc,
    getDocs,
    arrayUnion,
    serverTimestamp,
    arrayRemove,
    query,
    orderBy,
    limit
} from "firebase/firestore"

// コンポーネントのインポート
import Header from './Header.vue'
import AddItemForm from './AddItemForm.vue'
import ShoppingList from './ShoppingList.vue'
import ToastMessage from "./ToastMessage.vue"
import BottomNav from "./BottomNav.vue"

const router = useRouter()
const route = useRoute()

// ========
// state
// ========
const user = ref(null)  // ユーザー情報を管理するためのref
const userName = ref("") // ユーザー名の状態を管理するためのref
const userGroups = ref([])  // 所属グループ取得のためのref

const groupId = computed(() => route.query.group) 
const groupName = ref("")   // グループ名の状態を管理するためのref
const newGroupName = ref("")    // 新しいグループ名を管理するためのref
const currentGroup = ref(null)    // 現在のグループ情報を管理するためのref

const items = ref([])   // データ管理のためのref
const showForm = ref(false) // フォームの表示状態を管理するためのref
const editingItem = ref(null) // 編集中のアイテムを状態管理するためのref

const toastMessage = ref("") // トーストメッセージの状態を管理するためのref
const showToast = ref(false) // トーストの表示状態を管理するためのref
const isLoading = ref(false) // ローディング状態を管理するためのref

const notifications = ref([]) // 通知履歴を管理するためのref
const lastReadAt = ref(null) // 最後に通知を読んだ時間を管理するためのref

const activeTab = ref('list') // 現在のタブを管理するためのref
const showNotificationPanel  = ref(false) // 通知パネルの表示状態を管理するためのref

const hideComplete = ref(false) // 完了済みアイテムの表示/非表示を管理するためのref

const deleteItems = ref([]) // 削除履歴を管理するためのref
const showDeletedPanel = ref(false) // 削除履歴パネルの表示状態を管理するためのref

// ==============
// snapshot管理
// ==============
let unsubscribeItems = null
let unsubscribeGroup = null
let unsubscribeNotifications = null

const reloadGroup = (gid) => {
    if (!gid || !user.value) return

    if (unsubscribeItems) unsubscribeItems()
    if (unsubscribeGroup) unsubscribeGroup()
    if (unsubscribeNotifications) unsubscribeNotifications()

    // このグループの既読時刻を取得
    getDoc(doc(db, "users", user.value.uid)).then(userDoc => {
        if (userDoc.exists()) {
            const readMap = userDoc.data().lastReadNotificationAt || {}
            lastReadAt.value = readMap[gid] || 0
        }
    })

    unsubscribeItems = onSnapshot(
        collection(db, "groups", gid, "items"),
        (snapshot) => {
            items.value = snapshot.docs.map(doc => ({
                id: doc.id,
                ...doc.data()
            }))
            isLoading.value = false
        },
        (error) => {
            console.error("権限エラー:", error)
            isLoading.value = false
            displayToast("このグループにアクセスする権限がありません。")
        }
    )

    unsubscribeGroup = onSnapshot(
        doc(db, "groups", gid),
        (docSnap) => {
            if (docSnap.exists()) {
                currentGroup.value = docSnap.data()
                groupName.value = docSnap.data().name
            }
        }, (error) => {
            console.error("権限エラー:", error)
            displayToast("このグループにアクセスする権限がありません。")
        }
    )

    // 通知履歴のリアルタイム取得（最新30件、自分自身の追加分は除外）
    unsubscribeNotifications = onSnapshot(
        query(
            collection(db, "groups", gid, "notifications"),
            orderBy("createAt", "desc"),
            limit(30)
        ),
        (snapshot) => {
            notifications.value = snapshot.docs
            .map(doc => ({ id: doc.id, ...doc.data() }))
            .filter(n => n.addedByUid !== user.value.uid) // 自分が追加した通知は除外
        }
    )
}

// ==========
// 初期処理
// ==========
onMounted(() => {
    onAuthStateChanged(auth, async (firebaseUser) => {

        if (!firebaseUser) {
            router.push('/login')
            return
        }

        user.value = firebaseUser

        await initUser(firebaseUser)
        await loadUserGroups()

        if (!groupId.value) {
            const newId = crypto.randomUUID()
            router.replace({ path: '/home', query: { group: newId } })
            return
        }

        await ensureJoinedGroup(groupId.value)
        reloadGroup(groupId.value)
    })
})

// ======================
// グループ切り替え監理
// ======================
watch(() => route.query.group, async (newGroupId)  => {
    if (!newGroupId) return

    isLoading.value = true

    await ensureJoinedGroup(newGroupId)

    reloadGroup(newGroupId)
})

// ==============
// ユーザー初期化
// ==============
const initUser = async (firebase) => {
    const userRef = doc(db, "users", firebase.uid)
    const userDoc = await getDoc(userRef)

    // usersが存在しない場合は初期化（グループ情報等の非公開データ）
    if (!userDoc.exists()) {
        await setDoc(userRef, {
            email: firebase.email,
            groups: []
        })
    }

    // publicUsersが存在しない場合は初期化（名前の公開データ）
    const publicUsersRef = doc(db,  "publicUsers",  firebase.uid)
    const publicUsersDoc = await getDoc(publicUsersRef)

    if (!publicUsersDoc.exists()) {
        await setDoc(publicUsersRef, {
            name: "名前なし"
        })
    }
    
    // 名前はpublicUsersから取得
    const latestPublicUser = await getDoc(publicUsersRef)
    userName.value = latestPublicUser.data().name
}

// =============
// グループ取得
// =============
const loadUserGroups = async () => {
    const userDoc = await getDoc(doc(db, "users", user.value.uid))
    if (!userDoc.exists()) return

    const groupIds = userDoc.data().groups || []
    
    const promises = groupIds.map(gid => getDoc(doc(db, "groups", gid)))
    const results = await Promise.all(promises)

    userGroups.value = results.filter(doc => doc.exists()).map((doc, i) => ({
        id: groupIds[i],
        name: doc.exists() ? doc.data().name : "No Name"
    }))
}

// ============
// グループ作成
// ============
const createNewGroup = async () => {
    if (!newGroupName.value) {
        alert("グループ名を入力してください")
        return
    }

    const newGroupId = crypto.randomUUID()

    // groupsに新しいグループを作成
    await setDoc(doc(db, "groups", newGroupId), {
        name: newGroupName.value,
        members: [user.value.uid],
        ownerId: user.value.uid,
        isPublic: true,
        createdAt: serverTimestamp()
    })

    // ユーザー更新
    await updateDoc(doc(db, "users", user.value.uid), { groups: arrayUnion(newGroupId) })

    newGroupName.value = ""

    // ユーザーのグループ情報を再読み込み
    await loadUserGroups()

    // 新しいグループに切り替える
    router.replace({ path: '/home', query: { group: newGroupId } })
}

// ================
// グループ切り替え
// ================
const switchGroup = async (gid) => {
    if  (gid === groupId.value) return

    isLoading.value = true

    router.push({ path: '/home', query: { group: gid } })
    displayToast("🔄 グループを切り替えました")
}

// ==============
// 初回参加判定
// ==============
const ensureJoinedGroup = async (gid) => {
    if (!user.value) return

    const ref = doc(db, "groups", gid)
    const snap = await getDoc(ref)

    if (!snap.exists()) return
    const members = snap.data().members || []

    if (members.includes(user.value.uid)) return

    try {
        const newMembers = [...members, user.value.uid]

        await updateDoc (ref, { members: newMembers })

        await updateDoc(doc(db, "users", user.value.uid),
            { groups: arrayUnion(gid) })
        
        // 通知をFirestoreに保存
        await addDoc(
            collection(db, "groups", gid, "notifications"),
            {
                text: `${userName.value} さんがグループに参加しました。`,
                createAt: serverTimestamp()
            }
        )

        // トースト表示
        displayToast("🎉 グループに参加しました！")

    } catch (error) {
        throw error
    }
}

// =======================
// 通知の上限管理（30件まで）
// =======================
const pruneNotifications = async (gid)  => {
    const snapshot = await getDocs(
        query(
            collection(db, "groups", gid, "notifications"),
            orderBy("createAt", "asc")
        )
    )

    const docs = snapshot.docs
    const maxLimit = 30

    if (docs.length > maxLimit) {
        const toDelete = docs.slice(0, docs.length - maxLimit)
        await Promise.all(
            toDelete.map(d => deleteDoc(doc(db, "groups", gid, "notifications", d.id)))
        )
    }
}

// ===============
// トースト表示関数
// ===============
const displayToast = (message) => {
    toastMessage.value = message
    showToast.value = true

    setTimeout(() => {
        showToast.value = false
    },  3000)
}

// ==================
// アイテム追加/更新
// ==================
const AddItem = async (itemName, quantity, memo, category) => {
    if (!itemName) return
    
    if (editingItem.value?.id) {
    await updateDoc(
        doc(
            db,
            "groups",
            groupId.value,
            "items",
            editingItem.value.id
        ),
        {
            name: itemName,
            quantity:  quantity ||  1,
            memo: memo || '',
            category: category || '',
            updatedAt: serverTimestamp()
        }
    )
        displayToast("🔄 更新しました")
        editingItem.value =null
    } else {
        await addDoc(
                collection(
                db,
                "groups",
                groupId.value,
                "items"
            ),
            {
                name: itemName,
                quantity: quantity || 1,
                memo: memo || '',
                category: category || '',
                userName: userName.value || "名無し",
                isDone: false,
                doneBy: '',
                createdAt: serverTimestamp(),
                updatedAt: serverTimestamp()
            }
        )

        await addDoc(
            collection(
                db, 
                "groups", 
                groupId.value, 
                "notifications"
            ),
            {
                type: "item_added",
                text: `${userName.value} さんが「${itemName}」を追加しました`,
                addedByUid: user.value.uid,
                createAt: serverTimestamp()
            }
        )

        // 通知上限管理
        await pruneNotifications(groupId.value)

        displayToast("🛒 追加しました")
    }
    showForm.value = false
}

// ========================
// アイテムの編集開始する関数
// ========================
const startEdit = (item) => {
    editingItem.value = item
    showForm.value = true
}

// ===================
// フォームを閉じる関数
// ===================
const closeForm = () => {
    showForm.value = false
    editingItem.value = null
}

// =============
// アイテム削除
// =============
const deleteItem = async (id) => {
    // 削除前にアイテム情報を取得
    const targetItem = items.value.find(item => item.id === id)

    if (targetItem) {
        // 削除履歴に保存
        await addDoc(
            collection(db, "groups", groupId.value, "deletedItems"),
            {
                name: targetItem.name,
                quantity: targetItem.quantity,
                memo: targetItem.memo || '',
                category: targetItem.category || '',
                userName: targetItem.userName || '',
                deletedBy: userName.value,
                deletedAt: serverTimestamp()
            }
        )
        // 削除履歴の上限管理（30件まで）
        await pruneDeleteItems(groupId.value)
    } 

    await deleteDoc(doc(db, "groups", groupId.value, "items", id))
    displayToast("🗑️ 削除履歴に移動しました")
    items.value = items.value.filter(item => item.id !== id)
}

// ============
// ログアウト
// ============
const logout = async () => {
    if (unsubscribeItems) unsubscribeItems()
    if (unsubscribeGroup) unsubscribeGroup()
    if (unsubscribeNotifications) unsubscribeNotifications()

    await signOut(auth)
    router.push('/login')
    
    user.value = null
    items.value = []
}

// ============================
// アイテムの完了状態を切り替える
// ============================
const toggleItem = async (id, isDone) => {
    if (isDone === undefined) return

    await updateDoc(
    doc(db, "groups", groupId.value, "items", id),
    {
        isDone: isDone,
        doneBy: isDone ? userName.value : "" 
    }
    )
    displayToast(isDone ? "✅️ checkしました" : "checkを外しました")
}

const copyShareLink = async () => {
    await navigator.clipboard.writeText(location.href)
    displayToast("🔗 共有リンクをコピーしました")
}

// ==================
// アイテムのカウント
// ==================
const remainingCount = computed(() => {
    return items.value.filter(item => !item.isDone).length
})

// ===========================
// 管理者判定 計画中のため非機能
// ===========================
const isAdmin = computed(() => {
    return currentGroup.value?.members?.some(
        m => m.uid === user.value.uid && m.role === "admin"
    )
})

// ==================
// プロフィールへ遷移
// ==================
const goProfile = () => {
    router.push('/profile')
}

// ======================
// グループ管理画面へ遷移
// ======================
const goGroupSetting = () => {
    router.push(`/group/${groupId.value}/setting`)
}

// ======================
// 通知の未読判定
// ======================
const hasUnread = computed(() => {
    return notifications.value.some(n => {
        if (!n.createAt) return false
        return n.createAt.toMillis() > lastReadAt.value
    })
})

// ======================
// タブ切り替え時の処理
// ======================
const onTabChange = async (tab) =>  {
    activeTab.value = tab

    // 通知タブを開いたら既読にする
    if (tab === 'notifications') {
        const now = Date.now()
        lastReadAt.value = now
        await updateDoc(doc(db, "users", user.value.uid), {
            [`lastReadNotificationAt.${groupId.value}`]: now
        })
    }
}

// ==================================
// 完了済みアイテムの表示/非表示切り替え
// ==================================
const toggleHide = () => {
    hideComplete.value = !hideComplete.value
}

// ============================
// 削除履歴の上限管理（30件まで）
// ============================
const pruneDeleteItems = async (gid) => {
    const snapshot = await getDocs(
        query(
            collection(db, "groups", gid, "deletedItems"),
            orderBy("deletedAt", "asc")
        )
    )

    const docs = snapshot.docs
    const maxLimit = 30

    if (docs.length > maxLimit) {
        const toDelete = docs.slice(0,  docs.length - maxLimit)
        await Promise.all(
            toDelete.map(d => deleteDoc(doc(db, "groups", gid, "deletedItems", d.id)))
        )
    }
}

// ==============
// アイテム復元
// ==============
const restoreItem = async (deleteItem) => {
    // アイテムを復元
    await addDoc(
        collection(db, "groups", groupId.value, "items"),
        {
            name: deleteItem.name,
            quantity: deleteItem.quantity,
            memo: deleteItem.memo || '',
            category: deleteItem.category || '',
            userName: deleteItem.userName || '',
            isDone: false,
            doneBy: '',
            createdAt: serverTimestamp(),
            updatedAt: serverTimestamp()
        }
    )

    // 削除履歴から削除
    await deleteDoc(doc(db, "groups", groupId.value, "deletedItems", deleteItem.id))

    // モーダルの一覧を更新
    await loadDeleteItems()

    displayToast("♻️ アイテムを復元しました")
}

// ===============
// 削除履歴を取得
// ===============
const loadDeleteItems = async () => {
    const snapshot = await getDocs(
        query(
            collection(db, "groups", groupId.value, "deletedItems"),
            orderBy("deletedAt", "desc"),
            limit(30)
        )
    )
    deleteItems.value = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }))
}
const openDeletePanel = async () => {
    await loadDeleteItems()
    showDeletedPanel.value = true
}
</script>