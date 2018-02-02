# Project_4 : Big File System
This mark down is for design new thread that called LWP

## Prerequisite
--------------------------------------

### Present file system

*  xv6, in inode 12 pointers used for direct direct data block mapping.

*  Last pointer used for single indirect data block mapping - 128 data blocks.

*  We need to implement a double indirect block to increase the capacity of the file - 128*128 blocks.

*  We need to change value *FSSZIE* as 2000 in param.h

*  We need to change *NDIRECT*, *MAXFILE* and *dinode* in fs.h like below.

~~~
#define NDIRECT 11
#define NINDIRECT (BSIZE / sizeof(uint))
#define MAXFILE (NDIRECT + NINDIRECT + NINDIRECT*NINDIRECT)

//On-disk inode structure
struct dinode {
    .....
    uint addrs[NDIRECT+2];   // Data block addresses
 };
~~~

*  We need to change *inode* in file.h like below.

~~~
struct inode {
   .....
   uint addrs[NDIRECT+2];
 };
~~~

## Scheme
--------------------------------------

### Expand the maximum size of a file

*  Unlike the existing inode addrs[], 11 pointers used for direct data block.

*  Additionally one pointer for single indirect data block and another one for double indirect data block.

*  Finally, (11) + (128) + (128 * 128) blocks can be used.

#### 1. bmap() in fs.c

*  Make a new condition that guarantee double indirect block.

*  First allocate first indirect block.

*  Second allocate second indirect block by divided *NINDIRECT*.

*  Third allocate data blocks by rest of *NINDIRECT*.

*  Attach code for detail.

~~~
 static uint
 bmap(struct inode *ip, uint bn)
 {
   .....
   if(bn < NINDIRECT){
      ......
     return addr;
   }
   bn -= NINDIRECT;
 
   if(bn < NINDIRECT*NINDIRECT){
     
     // Load double indirect block, allocating if necessory.
     // Allocate first indirect block.
     if((addr = ip->addrs[NDIRECT+1]) == 0)
         ip->addrs[NDIRECT+1] = addr = balloc(ip->dev);
     bp = bread(ip->dev,addr);
     a = (uint*)bp->data;

     // Allocate second indirect block.
     if((addr = a[(bn / NINDIRECT)]) == 0){
         a[(bn / NINDIRECT)] = addr = balloc(ip->dev);
         log_write(bp);
     }
     brelse(bp);
     bp = bread(ip->dev, addr);
     a = (uint*)bp->data;
 
     // Allocate data block.
     if((addr = a[(bn % NINDIRECT)]) == 0){
         a[(bn % NINDIRECT)] = addr = balloc(ip->dev);
         log_write(bp);
     }
     brelse(bp);

     return addr;
   }
 
   panic("bmap: out of range");
 }

~~~  

#### 2. itrunc() in fs.c

*  Make a new condition that guarantee free double indirect blocks.

*  Make a double loop for free used data blocks.

*  Attach code for detail.

~~~
 static void
 itrunc(struct inode *ip)
 {
   .....

   if(ip->addrs[NDIRECT]){
       .....
   }
 
   if(ip->addrs[NDIRECT+1]){
     bp = bread(ip->dev, ip->addrs[NDIRECT+1]);
     a = (uint*)bp->data;
     for(i = 0; i < NINDIRECT; i++){
         if(a[i]){
             bbp = bread(ip->dev, a[i]);
             b = (uint*)bbp->data;
             for(j = 0; j < NINDIRECT; j++){
                 if(b[j])
                     bfree(ip->dev, b[j]);
             }
             brelse(bbp);
             bfree(ip->dev,a[i]);
             a[i] = 0;
         }
     }
     brelse(bp);
     bfree(ip->dev, ip->addrs[NDIRECT+1]);
     ip->addrs[NDIRECT] = 0;
   }
     .....
 }
