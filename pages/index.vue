<template>
    <div class="flex flex-col w-full min-h-screen bg-[#f6f6f6]">
        <!-- Header -->
        <div class="text-base font-bold text-white bg-[#3b62f0] p-[16px] flex items-center justify-between shadow-xl">
            <div class="flex items-center gap-2">
                <img src="/assets/image/healink.png" class="w-[32px] h-[32px]" />
                <span>Healink - System Dashboard</span>
            </div>
            <div class="flex items-center gap-3">
                <span class="text-sm">{{ currentUser.fullname }}</span>
                <div class="w-8 h-8 bg-white rounded-full flex items-center justify-center text-[#3b62f0] font-bold text-lg">
                    🏥
                </div>
            </div>
        </div>

        <!-- Main Content -->
        <div class="flex flex-col md:flex-row flex-1 p-[16px] gap-4">
            
            <!-- Left Panel - Daftar Dokter -->
            <div class="flex flex-col w-full md:w-[45%] bg-white rounded-xl shadow-lg p-4 md:p-6">
                <!-- Add Doctor Button -->
                <button 
                    @click="showAddDoctorModal = true"
                    class="w-full px-4 md:px-6 py-3 bg-[#3b62f0] text-white text-base md:text-lg font-semibold rounded-lg hover:bg-[#244fec] focus:outline-none focus:ring-2 focus:ring-[#3b62f0] mb-4 md:mb-6"
                >
                    Tambahkan dokter
                </button>

                <!-- Daftar Dokter -->
                <h3 class="text-lg md:text-xl font-bold mb-3 md:mb-4">Daftar dokter</h3>
                
                <div class="flex flex-col gap-3 overflow-y-auto max-h-[400px] md:max-h-[500px]">
                    <!-- My Approved Doctors -->
                    <div 
                        v-for="doctor in myApprovedDoctors" 
                        :key="doctor.id"
                        class="flex flex-col sm:flex-row items-start sm:items-center gap-3 p-3 bg-white border border-gray-200 rounded-lg"
                    >
                        <div class="w-12 h-12 md:w-16 md:h-16 flex items-center justify-center text-3xl md:text-4xl">
                            👨‍⚕️
                        </div>
                        <div class="flex-1 min-w-0">
                            <p class="font-semibold text-sm md:text-base truncate">{{ doctor.doctorFullName }}</p>
                        </div>
                        <div class="flex gap-2 w-full sm:w-auto">
                            <button 
                                @click="initiateMeet(doctor)"
                                class="flex-1 sm:flex-none px-3 md:px-4 py-2 bg-green-500 text-white text-xs md:text-sm rounded-lg hover:bg-green-600 whitespace-nowrap"
                            >
                                📞 Meet
                            </button>
                            <button 
                                @click="removeDoctor(doctor.id)"
                                class="flex-1 sm:flex-none px-3 md:px-4 py-2 bg-red-500 text-white text-xs md:text-sm rounded-lg hover:bg-red-600 whitespace-nowrap"
                            >
                                🗑️ Hapus
                            </button>
                        </div>
                    </div>

                    <!-- Pending Requests (dokter yang menunggu saya ACC) -->
                    <div 
                        v-for="request in pendingRequestsToMe" 
                        :key="request.id"
                        class="flex flex-col sm:flex-row items-start sm:items-center gap-3 p-3 bg-yellow-50 border border-yellow-200 rounded-lg"
                    >
                        <div class="w-12 h-12 md:w-16 md:h-16 flex items-center justify-center text-3xl md:text-4xl">
                            👨‍⚕️
                        </div>
                        <div class="flex-1 min-w-0">
                            <p class="font-semibold text-sm md:text-base truncate">{{ request.requesterFullName }}</p>
                            <p class="text-xs text-yellow-600">Meminta untuk menambahkan Anda</p>
                        </div>
                        <div class="flex gap-2 w-full sm:w-auto">
                            <button 
                                @click="approveRequest(request.id)"
                                class="flex-1 sm:flex-none px-3 md:px-4 py-2 bg-green-500 text-white text-xl md:text-2xl rounded-lg hover:bg-green-600"
                                title="Terima"
                            >
                                ✅
                            </button>
                            <button 
                                @click="rejectRequest(request.id)"
                                class="flex-1 sm:flex-none px-3 md:px-4 py-2 bg-red-500 text-white text-xl md:text-2xl rounded-lg hover:bg-red-600"
                                title="Tolak"
                            >
                                ❌
                            </button>
                        </div>
                    </div>

                    <!-- My Pending Requests (yang saya tambahkan tapi belum di-ACC) -->
                    <div 
                        v-for="myRequest in myPendingRequests" 
                        :key="myRequest.id"
                        class="flex flex-col sm:flex-row items-start sm:items-center gap-3 p-3 bg-gray-50 border border-gray-300 rounded-lg"
                    >
                        <div class="w-12 h-12 md:w-16 md:h-16 flex items-center justify-center text-3xl md:text-4xl">
                            👨‍⚕️
                        </div>
                        <div class="flex-1 min-w-0">
                            <p class="font-semibold text-sm md:text-base truncate">{{ myRequest.doctorFullName }}</p>
                            <p class="text-xs text-gray-500">Menunggu persetujuan dari dokter</p>
                        </div>
                        <button 
                            @click="cancelRequest(myRequest.id)"
                            class="w-full sm:w-auto px-3 md:px-4 py-2 bg-gray-400 text-white text-xs md:text-sm rounded-lg hover:bg-gray-500 whitespace-nowrap"
                        >
                            Batalkan
                        </button>
                    </div>

                    <!-- Empty State -->
                    <div v-if="myApprovedDoctors.length === 0 && pendingRequestsToMe.length === 0 && myPendingRequests.length === 0" class="text-center text-gray-500 py-8 text-sm">
                        Belum ada dokter
                    </div>
                </div>
            </div>

            <!-- Right Panel - Room Management -->
            <div class="flex flex-col w-full md:w-[55%] gap-4">
                
                <!-- Quick Meeting with Selected Doctor -->
                <div v-if="selectedDoctor" class="bg-white rounded-xl shadow-lg p-6">
                    <h2 class="text-xl font-bold text-[#3b62f0] mb-4">Quick Meeting</h2>
                    <div class="bg-gray-50 rounded-lg p-4 mb-4">
                        <p class="text-sm text-gray-600 mb-1">Meeting dengan:</p>
                        <p class="font-semibold text-gray-800">{{ selectedDoctor.doctorFullName }}</p>
                    </div>
                    <NuxtLink :to="`/host/${selectedDoctor.doctorId}/room`" class="w-full">
                        <button class="w-full bg-[#3b62f0] hover:bg-[#244fec] text-white rounded-lg px-4 py-3 font-medium transition-colors">
                            Mulai Meeting
                        </button>
                    </NuxtLink>
                    <button 
                        @click="selectedDoctor = null"
                        class="w-full mt-2 bg-gray-300 hover:bg-gray-400 text-gray-700 rounded-lg px-4 py-2 text-sm"
                    >
                        Batal
                    </button>
                </div>

                <!-- Generate New Room -->
                <div class="bg-white rounded-xl shadow-lg p-6">
                    <h2 class="text-xl font-bold text-[#3b62f0] mb-4">Buat Room Baru</h2>
                    <p class="text-sm text-gray-600 mb-4">Generate ID room untuk teleproctoring baru</p>
                    
                    <div class="bg-gray-50 rounded-lg p-4 mb-4 text-center">
                        <p class="text-sm text-gray-600 mb-2">Room ID:</p>
                        <p class="text-2xl font-bold text-[#3b62f0]">
                            {{ roomID || '-' }}
                        </p>
                    </div>

                    <button 
                        v-if="!roomID"
                        @click="generateRoomID" 
                        class="w-full bg-[#3b62f0] hover:bg-[#244fec] text-white rounded-lg px-4 py-3 font-medium transition-colors"
                    >
                        Generate Room ID
                    </button>
                    <div v-else class="space-y-2">
                        <NuxtLink :to="`/host/${roomID}/room`" class="block">
                            <button class="w-full bg-green-500 hover:bg-green-600 text-white rounded-lg px-4 py-3 font-medium">
                                Join Room
                            </button>
                        </NuxtLink>
                        <button 
                            @click="roomID = ''"
                            class="w-full bg-gray-300 hover:bg-gray-400 text-gray-700 rounded-lg px-4 py-2 text-sm"
                        >
                            Reset
                        </button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Add Doctor Modal -->
        <div 
            v-if="showAddDoctorModal" 
            class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4"
            @click.self="closeAddDoctorModal"
        >
            <div class="bg-white rounded-xl p-6 w-full max-w-md">
                <h3 class="text-xl font-bold mb-4">Tambah Dokter Baru</h3>
                
                <form @submit.prevent="addDoctor">
                    <div class="mb-4">
                        <label class="block text-sm font-medium text-gray-700 mb-1">Username Dokter</label>
                        <input 
                            type="text" 
                            v-model="newDoctorUsername"
                            placeholder="Masukkan username dokter"
                            required
                            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-[#3b62f0]"
                        />
                        <p class="text-xs text-gray-500 mt-1">Dokter akan menerima permintaan persetujuan</p>
                    </div>

                    <div v-if="addDoctorError" class="mb-4 text-red-600 text-sm">
                        {{ addDoctorError }}
                    </div>

                    <div class="flex gap-2">
                        <button 
                            type="button"
                            @click="closeAddDoctorModal"
                            class="flex-1 px-4 py-2 bg-gray-300 text-gray-700 rounded-lg hover:bg-gray-400"
                        >
                            Batal
                        </button>
                        <button 
                            type="submit"
                            :disabled="addingDoctor"
                            class="flex-1 px-4 py-2 bg-[#3b62f0] text-white rounded-lg hover:bg-[#244fec] disabled:opacity-50"
                        >
                            {{ addingDoctor ? 'Menambahkan...' : 'Tambah' }}
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>
</template>

<script setup lang="ts">
import { collection, query, where, getDocs, addDoc, updateDoc, deleteDoc, doc, onSnapshot, setDoc, getDoc } from 'firebase/firestore'
import type { Firestore } from 'firebase/firestore'

// Firestore instance
const { $firestore } = useNuxtApp()
const firestore = computed(() => $firestore as Firestore)
const router = useRouter()

// Hardcoded host user (auto-login)
const currentUser = ref({
    id: 'hardware1',
    userID: 'hardware1',
    username: 'sistem',
    fullname: 'Rumah Sakit Teleproctoring',
    fullName: 'Rumah Sakit Teleproctoring', // Untuk konsistensi dengan format doctor-lists
    role: 'host',
    password: null
})

// State
const showAddDoctorModal = ref(false)
const newDoctorUsername = ref('')
const addDoctorError = ref('')
const addingDoctor = ref(false)
const selectedDoctor = ref<any>(null)
const roomID = ref('')

// Doctors data - menggunakan struktur yang sama dengan dashboard doctor
const myApprovedDoctors = ref<any[]>([])
const pendingRequestsToMe = ref<any[]>([])
const myPendingRequests = ref<any[]>([])

// Ensure host user exists in Firestore
const ensureHostUserExists = async () => {
    try {
        const userRef = doc(firestore.value, 'users', currentUser.value.userID)
        const userSnap = await getDoc(userRef)
        
        if (!userSnap.exists()) {
            // Create host user if doesn't exist
            await setDoc(userRef, {
                fullname: currentUser.value.fullname,
                fullName: currentUser.value.fullName,
                password: null,
                role: currentUser.value.role,
                userID: currentUser.value.userID,
                username: currentUser.value.username,
                createdAt: new Date().toISOString()
            })
            console.log('✅ Host user created in Firestore')
        } else {
            console.log('✅ Host user already exists')
        }
    } catch (err) {
        console.error('❌ Error ensuring host user exists:', err)
    }
}

// Close modal
const closeAddDoctorModal = () => {
    showAddDoctorModal.value = false
    newDoctorUsername.value = ''
    addDoctorError.value = ''
}

// Initiate meeting - membuat active call notification
const initiateMeet = async (doctor: any) => {
    try {
        // Set selected doctor
        selectedDoctor.value = doctor
        
        // Create active call notification di Firestore
        const activeCallsRef = collection(firestore.value, 'active-calls')
        
        // Cek apakah sudah ada active call dengan dokter ini
        const existingCallQuery = query(
            activeCallsRef,
            where('callerId', '==', currentUser.value.id),
            where('receiverId', '==', doctor.doctorId)
        )
        const existingCalls = await getDocs(existingCallQuery)
        
        // Hapus call lama jika ada
        for (const doc of existingCalls.docs) {
            await deleteDoc(doc.ref)
        }
        
        // Buat active call baru
        await addDoc(activeCallsRef, {
            callerId: currentUser.value.id,
            callerFullName: currentUser.value.fullName,
            callerUsername: currentUser.value.username,
            receiverId: doctor.doctorId,
            receiverFullName: doctor.doctorFullName,
            receiverUsername: doctor.doctorUsername,
            roomId: doctor.doctorId, // Menggunakan doctorId sebagai roomId
            status: 'calling', // calling, accepted, declined, ended
            createdAt: new Date().toISOString()
        })
        
        console.log('📞 Active call created for:', doctor.doctorFullName)
    } catch (error) {
        console.error('Error creating active call:', error)
    }
}

// Add doctor (auto-approve untuk host, tapi dokter masih perlu approve)
const addDoctor = async () => {
    addDoctorError.value = ''
    addingDoctor.value = true

    try {
        const usersRef = collection(firestore.value, 'users')
        const q = query(usersRef, where('username', '==', newDoctorUsername.value))
        const querySnapshot = await getDocs(q)

        if (querySnapshot.empty) {
            addDoctorError.value = 'Username dokter tidak ditemukan'
            addingDoctor.value = false
            return
        }

        const doctorData = querySnapshot.docs[0].data()
        const doctorId = querySnapshot.docs[0].id

        if (doctorId === currentUser.value.id) {
            addDoctorError.value = 'Tidak dapat menambahkan diri sendiri'
            addingDoctor.value = false
            return
        }

        const doctorListRef = collection(firestore.value, 'doctor-lists')
        const existingQuery = query(
            doctorListRef, 
            where('requesterId', '==', currentUser.value.id),
            where('doctorId', '==', doctorId)
        )
        const existingSnapshot = await getDocs(existingQuery)

        if (!existingSnapshot.empty) {
            addDoctorError.value = 'Permintaan sudah ada atau dokter sudah dalam daftar'
            addingDoctor.value = false
            return
        }

        // Buat permintaan dari host ke dokter (pending - menunggu ACC dokter)
        await addDoc(doctorListRef, {
            requesterId: currentUser.value.id,
            requesterFullName: currentUser.value.fullName,
            requesterUsername: currentUser.value.username,
            doctorId: doctorId,
            doctorFullName: doctorData.fullname || doctorData.fullName,
            doctorUsername: doctorData.username,
            status: 'pending',
            createdAt: new Date().toISOString()
        })

        // LANGSUNG buat reciprocal relationship (approved) - dokter bisa langsung lihat host di daftarnya
        await addDoc(doctorListRef, {
            requesterId: doctorId,
            requesterFullName: doctorData.fullname || doctorData.fullName,
            requesterUsername: doctorData.username,
            doctorId: currentUser.value.id,
            doctorFullName: currentUser.value.fullName,
            doctorUsername: currentUser.value.username,
            status: 'approved', // Langsung approved untuk host
            createdAt: new Date().toISOString(),
            approvedAt: new Date().toISOString()
        })

        closeAddDoctorModal()
        alert('Permintaan berhasil dikirim! Host sudah muncul di daftar dokter. Menunggu persetujuan dari dokter.')
    } catch (error) {
        console.error('Error adding doctor:', error)
        addDoctorError.value = 'Terjadi kesalahan saat mengirim permintaan'
    } finally {
        addingDoctor.value = false
    }
}

// Approve request
const approveRequest = async (requestId: string) => {
    try {
        const doctorListRef = collection(firestore.value, 'doctor-lists')
        const requestDoc = await getDocs(query(doctorListRef, where('__name__', '==', requestId)))
        
        if (requestDoc.empty) {
            alert('Request tidak ditemukan')
            return
        }
        
        const requestData = requestDoc.docs[0].data()
        const requestRef = doc(firestore.value, 'doctor-lists', requestId)
        
        await updateDoc(requestRef, {
            status: 'approved',
            approvedAt: new Date().toISOString()
        })
        
        // Create reciprocal relationship
        await addDoc(doctorListRef, {
            requesterId: currentUser.value.id,
            requesterFullName: currentUser.value.fullName,
            requesterUsername: currentUser.value.username,
            doctorId: requestData.requesterId,
            doctorFullName: requestData.requesterFullName,
            doctorUsername: requestData.requesterUsername,
            status: 'approved',
            createdAt: new Date().toISOString(),
            approvedAt: new Date().toISOString()
        })
        
        alert('Permintaan disetujui! Dokter telah ditambahkan ke daftar Anda.')
    } catch (error) {
        console.error('Error approving request:', error)
        alert('Terjadi kesalahan saat menyetujui permintaan')
    }
}

// Reject request
const rejectRequest = async (requestId: string) => {
    if (!confirm('Apakah Anda yakin ingin menolak permintaan ini?')) return
    
    try {
        const requestRef = doc(firestore.value, 'doctor-lists', requestId)
        await deleteDoc(requestRef)
        alert('Permintaan ditolak')
    } catch (error) {
        console.error('Error rejecting request:', error)
        alert('Terjadi kesalahan saat menolak permintaan')
    }
}

// Cancel request
const cancelRequest = async (requestId: string) => {
    if (!confirm('Apakah Anda yakin ingin membatalkan permintaan ini?')) return
    
    try {
        const requestRef = doc(firestore.value, 'doctor-lists', requestId)
        await deleteDoc(requestRef)
    } catch (error) {
        console.error('Error canceling request:', error)
        alert('Terjadi kesalahan saat membatalkan permintaan')
    }
}

// Remove doctor
const removeDoctor = async (relationId: string) => {
    if (!confirm('Apakah Anda yakin ingin menghapus dokter dari daftar?')) return
    
    try {
        const relationRef = doc(firestore.value, 'doctor-lists', relationId)
        const relationDoc = await getDocs(query(collection(firestore.value, 'doctor-lists'), where('__name__', '==', relationId)))
        
        if (!relationDoc.empty) {
            const relationData = relationDoc.docs[0].data()
            await deleteDoc(relationRef)
            
            // Remove reciprocal relationship
            const reciprocalQuery = query(
                collection(firestore.value, 'doctor-lists'),
                where('requesterId', '==', relationData.doctorId),
                where('doctorId', '==', currentUser.value.id),
                where('status', '==', 'approved')
            )
            const reciprocalDocs = await getDocs(reciprocalQuery)
            
            if (!reciprocalDocs.empty) {
                await deleteDoc(doc(firestore.value, 'doctor-lists', reciprocalDocs.docs[0].id))
            }
        }
        
        alert('Dokter berhasil dihapus dari daftar')
    } catch (error) {
        console.error('Error removing doctor:', error)
        alert('Terjadi kesalahan saat menghapus dokter')
    }
}

// Load doctor relations
const loadDoctorRelations = () => {
    const doctorListRef = collection(firestore.value, 'doctor-lists')
    
    // My approved doctors
    const q1 = query(
        doctorListRef, 
        where('requesterId', '==', currentUser.value.id),
        where('status', '==', 'approved')
    )
    
    // Pending requests to me
    const q2 = query(
        doctorListRef,
        where('doctorId', '==', currentUser.value.id),
        where('status', '==', 'pending')
    )
    
    // My pending requests
    const q3 = query(
        doctorListRef,
        where('requesterId', '==', currentUser.value.id),
        where('status', '==', 'pending')
    )

    onSnapshot(q1, (snapshot) => {
        myApprovedDoctors.value = snapshot.docs.map(doc => ({
            id: doc.id,
            ...doc.data()
        }))
    })

    onSnapshot(q2, (snapshot) => {
        pendingRequestsToMe.value = snapshot.docs.map(doc => ({
            id: doc.id,
            ...doc.data()
        }))
    })

    onSnapshot(q3, (snapshot) => {
        myPendingRequests.value = snapshot.docs.map(doc => ({
            id: doc.id,
            ...doc.data()
        }))
    })
}

// Generate room ID
const generateRoomID = () => {
    if (roomID.value) return

    const generatedID = Math.random().toString(36).substring(2, 7).toUpperCase()
    const prefixID = 'RS'

    roomID.value = `${prefixID}-${generatedID}`
    console.log('✅ Generated Room ID:', roomID.value)
}

// Mount
onMounted(async () => {
    await ensureHostUserExists()
    loadDoctorRelations()
    
    console.log('🔐 Auto-logged in as Host:', currentUser.value.fullname)
    console.log('👤 Role:', currentUser.value.role)
    console.log('🆔 UserID:', currentUser.value.userID)
})
</script>

<style scoped>
/* Scrollbar styling for better UX */
::-webkit-scrollbar {
    width: 8px;
}

::-webkit-scrollbar-track {
    background: #f1f1f1;
    border-radius: 4px;
}

::-webkit-scrollbar-thumb {
    background: #3b62f0;
    border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
    background: #244fec;
}
</style>