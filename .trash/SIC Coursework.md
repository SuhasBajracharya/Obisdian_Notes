## RC4 cipher 

### Procedure

- Uses an S array of length 256 where S[0] = 0 to S[255] = 255
- Has a key e.g key = "I AM THE KEY";
- Key encoding using ASCII gives 73 32 65 77 32 84 72 69 32 75 69 89
- Has a key array of length 256 as well k[0] to k[255]
- Element of the key array are repeated i.e. k [0] = 73, k[11] =89, k[12]= 73, k[13] = 32, k[255] = ?

## Algorithms

### Key Scheduling Algorithm

j = 0
for i = 0 to 255 do 
	j = j + S[i] + K[i] mod 256
	swap S[i] and S[j]
End for

### Pseudo-Random Generation Algorithm

set i and j back to 0

for i = i + 1 to length of PT
	j=(j + S[i]) mod 256
	swap S[i] and S[j]
	t = S[i] + S[j] mod 256
	 KeyStream = S[t]
End for

## Encryption and Decryption

CT = PT XOR KeyStream
Pt = CT XOR KeyStream
