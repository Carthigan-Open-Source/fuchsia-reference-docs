<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.posix

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>




## **ENUMS**

### Errno [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Errno data-text="Errno"}
Type: <code>int32</code>

*Defined in [fuchsia.posix/error.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix/error.fidl;l=10)*
<p>POSIX style errnos.</p>
<p>See https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/errno.h.html for more information.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Errno.EPERM">
<td><h3 id="Errno.EPERM" class="add-link hide-from-toc">EPERM</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOENT">
<td><h3 id="Errno.ENOENT" class="add-link hide-from-toc">ENOENT</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ESRCH">
<td><h3 id="Errno.ESRCH" class="add-link hide-from-toc">ESRCH</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EINTR">
<td><h3 id="Errno.EINTR" class="add-link hide-from-toc">EINTR</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EIO">
<td><h3 id="Errno.EIO" class="add-link hide-from-toc">EIO</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENXIO">
<td><h3 id="Errno.ENXIO" class="add-link hide-from-toc">ENXIO</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="Errno.E2BIG">
<td><h3 id="Errno.E2BIG" class="add-link hide-from-toc">E2BIG</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOEXEC">
<td><h3 id="Errno.ENOEXEC" class="add-link hide-from-toc">ENOEXEC</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EBADF">
<td><h3 id="Errno.EBADF" class="add-link hide-from-toc">EBADF</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ECHILD">
<td><h3 id="Errno.ECHILD" class="add-link hide-from-toc">ECHILD</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EAGAIN">
<td><h3 id="Errno.EAGAIN" class="add-link hide-from-toc">EAGAIN</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOMEM">
<td><h3 id="Errno.ENOMEM" class="add-link hide-from-toc">ENOMEM</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EACCES">
<td><h3 id="Errno.EACCES" class="add-link hide-from-toc">EACCES</h3></td>
            <td><code>13</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EFAULT">
<td><h3 id="Errno.EFAULT" class="add-link hide-from-toc">EFAULT</h3></td>
            <td><code>14</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOTBLK">
<td><h3 id="Errno.ENOTBLK" class="add-link hide-from-toc">ENOTBLK</h3></td>
            <td><code>15</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EBUSY">
<td><h3 id="Errno.EBUSY" class="add-link hide-from-toc">EBUSY</h3></td>
            <td><code>16</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EEXIST">
<td><h3 id="Errno.EEXIST" class="add-link hide-from-toc">EEXIST</h3></td>
            <td><code>17</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EXDEV">
<td><h3 id="Errno.EXDEV" class="add-link hide-from-toc">EXDEV</h3></td>
            <td><code>18</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENODEV">
<td><h3 id="Errno.ENODEV" class="add-link hide-from-toc">ENODEV</h3></td>
            <td><code>19</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOTDIR">
<td><h3 id="Errno.ENOTDIR" class="add-link hide-from-toc">ENOTDIR</h3></td>
            <td><code>20</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EISDIR">
<td><h3 id="Errno.EISDIR" class="add-link hide-from-toc">EISDIR</h3></td>
            <td><code>21</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EINVAL">
<td><h3 id="Errno.EINVAL" class="add-link hide-from-toc">EINVAL</h3></td>
            <td><code>22</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENFILE">
<td><h3 id="Errno.ENFILE" class="add-link hide-from-toc">ENFILE</h3></td>
            <td><code>23</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EMFILE">
<td><h3 id="Errno.EMFILE" class="add-link hide-from-toc">EMFILE</h3></td>
            <td><code>24</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOTTY">
<td><h3 id="Errno.ENOTTY" class="add-link hide-from-toc">ENOTTY</h3></td>
            <td><code>25</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ETXTBSY">
<td><h3 id="Errno.ETXTBSY" class="add-link hide-from-toc">ETXTBSY</h3></td>
            <td><code>26</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EFBIG">
<td><h3 id="Errno.EFBIG" class="add-link hide-from-toc">EFBIG</h3></td>
            <td><code>27</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOSPC">
<td><h3 id="Errno.ENOSPC" class="add-link hide-from-toc">ENOSPC</h3></td>
            <td><code>28</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ESPIPE">
<td><h3 id="Errno.ESPIPE" class="add-link hide-from-toc">ESPIPE</h3></td>
            <td><code>29</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EROFS">
<td><h3 id="Errno.EROFS" class="add-link hide-from-toc">EROFS</h3></td>
            <td><code>30</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EMLINK">
<td><h3 id="Errno.EMLINK" class="add-link hide-from-toc">EMLINK</h3></td>
            <td><code>31</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EPIPE">
<td><h3 id="Errno.EPIPE" class="add-link hide-from-toc">EPIPE</h3></td>
            <td><code>32</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EDOM">
<td><h3 id="Errno.EDOM" class="add-link hide-from-toc">EDOM</h3></td>
            <td><code>33</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ERANGE">
<td><h3 id="Errno.ERANGE" class="add-link hide-from-toc">ERANGE</h3></td>
            <td><code>34</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EDEADLK">
<td><h3 id="Errno.EDEADLK" class="add-link hide-from-toc">EDEADLK</h3></td>
            <td><code>35</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENAMETOOLONG">
<td><h3 id="Errno.ENAMETOOLONG" class="add-link hide-from-toc">ENAMETOOLONG</h3></td>
            <td><code>36</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOLCK">
<td><h3 id="Errno.ENOLCK" class="add-link hide-from-toc">ENOLCK</h3></td>
            <td><code>37</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOSYS">
<td><h3 id="Errno.ENOSYS" class="add-link hide-from-toc">ENOSYS</h3></td>
            <td><code>38</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOTEMPTY">
<td><h3 id="Errno.ENOTEMPTY" class="add-link hide-from-toc">ENOTEMPTY</h3></td>
            <td><code>39</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ELOOP">
<td><h3 id="Errno.ELOOP" class="add-link hide-from-toc">ELOOP</h3></td>
            <td><code>40</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOMSG">
<td><h3 id="Errno.ENOMSG" class="add-link hide-from-toc">ENOMSG</h3></td>
            <td><code>42</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EIDRM">
<td><h3 id="Errno.EIDRM" class="add-link hide-from-toc">EIDRM</h3></td>
            <td><code>43</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ECHRNG">
<td><h3 id="Errno.ECHRNG" class="add-link hide-from-toc">ECHRNG</h3></td>
            <td><code>44</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EL2NSYNC">
<td><h3 id="Errno.EL2NSYNC" class="add-link hide-from-toc">EL2NSYNC</h3></td>
            <td><code>45</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EL3HLT">
<td><h3 id="Errno.EL3HLT" class="add-link hide-from-toc">EL3HLT</h3></td>
            <td><code>46</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EL3RST">
<td><h3 id="Errno.EL3RST" class="add-link hide-from-toc">EL3RST</h3></td>
            <td><code>47</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ELNRNG">
<td><h3 id="Errno.ELNRNG" class="add-link hide-from-toc">ELNRNG</h3></td>
            <td><code>48</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EUNATCH">
<td><h3 id="Errno.EUNATCH" class="add-link hide-from-toc">EUNATCH</h3></td>
            <td><code>49</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOCSI">
<td><h3 id="Errno.ENOCSI" class="add-link hide-from-toc">ENOCSI</h3></td>
            <td><code>50</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EL2HLT">
<td><h3 id="Errno.EL2HLT" class="add-link hide-from-toc">EL2HLT</h3></td>
            <td><code>51</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EBADE">
<td><h3 id="Errno.EBADE" class="add-link hide-from-toc">EBADE</h3></td>
            <td><code>52</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EBADR">
<td><h3 id="Errno.EBADR" class="add-link hide-from-toc">EBADR</h3></td>
            <td><code>53</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EXFULL">
<td><h3 id="Errno.EXFULL" class="add-link hide-from-toc">EXFULL</h3></td>
            <td><code>54</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOANO">
<td><h3 id="Errno.ENOANO" class="add-link hide-from-toc">ENOANO</h3></td>
            <td><code>55</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EBADRQC">
<td><h3 id="Errno.EBADRQC" class="add-link hide-from-toc">EBADRQC</h3></td>
            <td><code>56</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EBADSLT">
<td><h3 id="Errno.EBADSLT" class="add-link hide-from-toc">EBADSLT</h3></td>
            <td><code>57</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EBFONT">
<td><h3 id="Errno.EBFONT" class="add-link hide-from-toc">EBFONT</h3></td>
            <td><code>59</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOSTR">
<td><h3 id="Errno.ENOSTR" class="add-link hide-from-toc">ENOSTR</h3></td>
            <td><code>60</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENODATA">
<td><h3 id="Errno.ENODATA" class="add-link hide-from-toc">ENODATA</h3></td>
            <td><code>61</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ETIME">
<td><h3 id="Errno.ETIME" class="add-link hide-from-toc">ETIME</h3></td>
            <td><code>62</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOSR">
<td><h3 id="Errno.ENOSR" class="add-link hide-from-toc">ENOSR</h3></td>
            <td><code>63</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENONET">
<td><h3 id="Errno.ENONET" class="add-link hide-from-toc">ENONET</h3></td>
            <td><code>64</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOPKG">
<td><h3 id="Errno.ENOPKG" class="add-link hide-from-toc">ENOPKG</h3></td>
            <td><code>65</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EREMOTE">
<td><h3 id="Errno.EREMOTE" class="add-link hide-from-toc">EREMOTE</h3></td>
            <td><code>66</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOLINK">
<td><h3 id="Errno.ENOLINK" class="add-link hide-from-toc">ENOLINK</h3></td>
            <td><code>67</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EADV">
<td><h3 id="Errno.EADV" class="add-link hide-from-toc">EADV</h3></td>
            <td><code>68</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ESRMNT">
<td><h3 id="Errno.ESRMNT" class="add-link hide-from-toc">ESRMNT</h3></td>
            <td><code>69</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ECOMM">
<td><h3 id="Errno.ECOMM" class="add-link hide-from-toc">ECOMM</h3></td>
            <td><code>70</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EPROTO">
<td><h3 id="Errno.EPROTO" class="add-link hide-from-toc">EPROTO</h3></td>
            <td><code>71</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EMULTIHOP">
<td><h3 id="Errno.EMULTIHOP" class="add-link hide-from-toc">EMULTIHOP</h3></td>
            <td><code>72</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EDOTDOT">
<td><h3 id="Errno.EDOTDOT" class="add-link hide-from-toc">EDOTDOT</h3></td>
            <td><code>73</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EBADMSG">
<td><h3 id="Errno.EBADMSG" class="add-link hide-from-toc">EBADMSG</h3></td>
            <td><code>74</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EOVERFLOW">
<td><h3 id="Errno.EOVERFLOW" class="add-link hide-from-toc">EOVERFLOW</h3></td>
            <td><code>75</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOTUNIQ">
<td><h3 id="Errno.ENOTUNIQ" class="add-link hide-from-toc">ENOTUNIQ</h3></td>
            <td><code>76</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EBADFD">
<td><h3 id="Errno.EBADFD" class="add-link hide-from-toc">EBADFD</h3></td>
            <td><code>77</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EREMCHG">
<td><h3 id="Errno.EREMCHG" class="add-link hide-from-toc">EREMCHG</h3></td>
            <td><code>78</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ELIBACC">
<td><h3 id="Errno.ELIBACC" class="add-link hide-from-toc">ELIBACC</h3></td>
            <td><code>79</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ELIBBAD">
<td><h3 id="Errno.ELIBBAD" class="add-link hide-from-toc">ELIBBAD</h3></td>
            <td><code>80</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ELIBSCN">
<td><h3 id="Errno.ELIBSCN" class="add-link hide-from-toc">ELIBSCN</h3></td>
            <td><code>81</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ELIBMAX">
<td><h3 id="Errno.ELIBMAX" class="add-link hide-from-toc">ELIBMAX</h3></td>
            <td><code>82</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ELIBEXEC">
<td><h3 id="Errno.ELIBEXEC" class="add-link hide-from-toc">ELIBEXEC</h3></td>
            <td><code>83</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EILSEQ">
<td><h3 id="Errno.EILSEQ" class="add-link hide-from-toc">EILSEQ</h3></td>
            <td><code>84</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ERESTART">
<td><h3 id="Errno.ERESTART" class="add-link hide-from-toc">ERESTART</h3></td>
            <td><code>85</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ESTRPIPE">
<td><h3 id="Errno.ESTRPIPE" class="add-link hide-from-toc">ESTRPIPE</h3></td>
            <td><code>86</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EUSERS">
<td><h3 id="Errno.EUSERS" class="add-link hide-from-toc">EUSERS</h3></td>
            <td><code>87</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOTSOCK">
<td><h3 id="Errno.ENOTSOCK" class="add-link hide-from-toc">ENOTSOCK</h3></td>
            <td><code>88</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EDESTADDRREQ">
<td><h3 id="Errno.EDESTADDRREQ" class="add-link hide-from-toc">EDESTADDRREQ</h3></td>
            <td><code>89</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EMSGSIZE">
<td><h3 id="Errno.EMSGSIZE" class="add-link hide-from-toc">EMSGSIZE</h3></td>
            <td><code>90</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EPROTOTYPE">
<td><h3 id="Errno.EPROTOTYPE" class="add-link hide-from-toc">EPROTOTYPE</h3></td>
            <td><code>91</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOPROTOOPT">
<td><h3 id="Errno.ENOPROTOOPT" class="add-link hide-from-toc">ENOPROTOOPT</h3></td>
            <td><code>92</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EPROTONOSUPPORT">
<td><h3 id="Errno.EPROTONOSUPPORT" class="add-link hide-from-toc">EPROTONOSUPPORT</h3></td>
            <td><code>93</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ESOCKTNOSUPPORT">
<td><h3 id="Errno.ESOCKTNOSUPPORT" class="add-link hide-from-toc">ESOCKTNOSUPPORT</h3></td>
            <td><code>94</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EOPNOTSUPP">
<td><h3 id="Errno.EOPNOTSUPP" class="add-link hide-from-toc">EOPNOTSUPP</h3></td>
            <td><code>95</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EPFNOSUPPORT">
<td><h3 id="Errno.EPFNOSUPPORT" class="add-link hide-from-toc">EPFNOSUPPORT</h3></td>
            <td><code>96</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EAFNOSUPPORT">
<td><h3 id="Errno.EAFNOSUPPORT" class="add-link hide-from-toc">EAFNOSUPPORT</h3></td>
            <td><code>97</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EADDRINUSE">
<td><h3 id="Errno.EADDRINUSE" class="add-link hide-from-toc">EADDRINUSE</h3></td>
            <td><code>98</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EADDRNOTAVAIL">
<td><h3 id="Errno.EADDRNOTAVAIL" class="add-link hide-from-toc">EADDRNOTAVAIL</h3></td>
            <td><code>99</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENETDOWN">
<td><h3 id="Errno.ENETDOWN" class="add-link hide-from-toc">ENETDOWN</h3></td>
            <td><code>100</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENETUNREACH">
<td><h3 id="Errno.ENETUNREACH" class="add-link hide-from-toc">ENETUNREACH</h3></td>
            <td><code>101</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENETRESET">
<td><h3 id="Errno.ENETRESET" class="add-link hide-from-toc">ENETRESET</h3></td>
            <td><code>102</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ECONNABORTED">
<td><h3 id="Errno.ECONNABORTED" class="add-link hide-from-toc">ECONNABORTED</h3></td>
            <td><code>103</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ECONNRESET">
<td><h3 id="Errno.ECONNRESET" class="add-link hide-from-toc">ECONNRESET</h3></td>
            <td><code>104</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOBUFS">
<td><h3 id="Errno.ENOBUFS" class="add-link hide-from-toc">ENOBUFS</h3></td>
            <td><code>105</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EISCONN">
<td><h3 id="Errno.EISCONN" class="add-link hide-from-toc">EISCONN</h3></td>
            <td><code>106</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOTCONN">
<td><h3 id="Errno.ENOTCONN" class="add-link hide-from-toc">ENOTCONN</h3></td>
            <td><code>107</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ESHUTDOWN">
<td><h3 id="Errno.ESHUTDOWN" class="add-link hide-from-toc">ESHUTDOWN</h3></td>
            <td><code>108</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ETOOMANYREFS">
<td><h3 id="Errno.ETOOMANYREFS" class="add-link hide-from-toc">ETOOMANYREFS</h3></td>
            <td><code>109</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ETIMEDOUT">
<td><h3 id="Errno.ETIMEDOUT" class="add-link hide-from-toc">ETIMEDOUT</h3></td>
            <td><code>110</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ECONNREFUSED">
<td><h3 id="Errno.ECONNREFUSED" class="add-link hide-from-toc">ECONNREFUSED</h3></td>
            <td><code>111</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EHOSTDOWN">
<td><h3 id="Errno.EHOSTDOWN" class="add-link hide-from-toc">EHOSTDOWN</h3></td>
            <td><code>112</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EHOSTUNREACH">
<td><h3 id="Errno.EHOSTUNREACH" class="add-link hide-from-toc">EHOSTUNREACH</h3></td>
            <td><code>113</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EALREADY">
<td><h3 id="Errno.EALREADY" class="add-link hide-from-toc">EALREADY</h3></td>
            <td><code>114</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EINPROGRESS">
<td><h3 id="Errno.EINPROGRESS" class="add-link hide-from-toc">EINPROGRESS</h3></td>
            <td><code>115</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ESTALE">
<td><h3 id="Errno.ESTALE" class="add-link hide-from-toc">ESTALE</h3></td>
            <td><code>116</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EUCLEAN">
<td><h3 id="Errno.EUCLEAN" class="add-link hide-from-toc">EUCLEAN</h3></td>
            <td><code>117</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOTNAM">
<td><h3 id="Errno.ENOTNAM" class="add-link hide-from-toc">ENOTNAM</h3></td>
            <td><code>118</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENAVAIL">
<td><h3 id="Errno.ENAVAIL" class="add-link hide-from-toc">ENAVAIL</h3></td>
            <td><code>119</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EISNAM">
<td><h3 id="Errno.EISNAM" class="add-link hide-from-toc">EISNAM</h3></td>
            <td><code>120</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EREMOTEIO">
<td><h3 id="Errno.EREMOTEIO" class="add-link hide-from-toc">EREMOTEIO</h3></td>
            <td><code>121</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EDQUOT">
<td><h3 id="Errno.EDQUOT" class="add-link hide-from-toc">EDQUOT</h3></td>
            <td><code>122</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOMEDIUM">
<td><h3 id="Errno.ENOMEDIUM" class="add-link hide-from-toc">ENOMEDIUM</h3></td>
            <td><code>123</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EMEDIUMTYPE">
<td><h3 id="Errno.EMEDIUMTYPE" class="add-link hide-from-toc">EMEDIUMTYPE</h3></td>
            <td><code>124</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ECANCELED">
<td><h3 id="Errno.ECANCELED" class="add-link hide-from-toc">ECANCELED</h3></td>
            <td><code>125</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOKEY">
<td><h3 id="Errno.ENOKEY" class="add-link hide-from-toc">ENOKEY</h3></td>
            <td><code>126</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EKEYEXPIRED">
<td><h3 id="Errno.EKEYEXPIRED" class="add-link hide-from-toc">EKEYEXPIRED</h3></td>
            <td><code>127</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EKEYREVOKED">
<td><h3 id="Errno.EKEYREVOKED" class="add-link hide-from-toc">EKEYREVOKED</h3></td>
            <td><code>128</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EKEYREJECTED">
<td><h3 id="Errno.EKEYREJECTED" class="add-link hide-from-toc">EKEYREJECTED</h3></td>
            <td><code>129</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EOWNERDEAD">
<td><h3 id="Errno.EOWNERDEAD" class="add-link hide-from-toc">EOWNERDEAD</h3></td>
            <td><code>130</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ENOTRECOVERABLE">
<td><h3 id="Errno.ENOTRECOVERABLE" class="add-link hide-from-toc">ENOTRECOVERABLE</h3></td>
            <td><code>131</code></td>
            <td></td>
        </tr>
        <tr id="Errno.ERFKILL">
<td><h3 id="Errno.ERFKILL" class="add-link hide-from-toc">ERFKILL</h3></td>
            <td><code>132</code></td>
            <td></td>
        </tr>
        <tr id="Errno.EHWPOISON">
<td><h3 id="Errno.EHWPOISON" class="add-link hide-from-toc">EHWPOISON</h3></td>
            <td><code>133</code></td>
            <td></td>
        </tr>
</table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="EDEADLOCK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix/error.fidl;l=150">EDEADLOCK</a></td>
            <td><p><code>EDEADLOCK</code> is aliased to <code>EDEADLK</code>.</p>
</td>
        </tr>
        <tr id="ENOTSUP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix/error.fidl;l=152">ENOTSUP</a></td>
            <td><p><code>ENOTSUP</code> is aliased to <code>EOPNOTSUPP</code>.</p>
</td>
        </tr>
        <tr id="EWOULDBLOCK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix/error.fidl;l=148">EWOULDBLOCK</a></td>
            <td><p><code>EWOULDBLOCK</code> is aliased to <code>EAGAIN</code>.</p>
</td>
        </tr>
</table>
